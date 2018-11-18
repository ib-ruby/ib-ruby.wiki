### Default Attributes
Contracts are defined by several attributes, depending on the security-type and additional requirements requested by exchanges. 

| Security | Necessary Attributes | Default Attributes | Sometimes Required Attributes |
| ------------------ | --------------------- | -------------------- | ----------------- |
| Stocks             | Symbol, Exchange, Currency      | Exchange: SMART, Currency: USD   | PrimaryExchange, TradingClass |
| Forex              | (+)                             | Exchange: IDEALPRO     |                 |
| Future             | (+) Expiry                      |              | Multiplier      |
| Option             | (+) Strike, Right               |              | Multiplier, TradingClass      |

Default values are defined in 
> (ib-ruby-root)/contract_config.yml

One can never be sure, if provided attributes are still valid, either because the IB-database changed or the asset simply changed trading-places or trading-requirements, leading in a trade in an unexpected asset or other unintended behaviour.
### Contract#Verify!
To ease the process of verification of given contract-attributes, a handy `verify!` method is provided.
```ruby
 > w =  IB::Symbols::Stocks.wfc
 > w.con_id
 => 0 
 > w.verify!
 => #<IB::Stock:0x0000000003ac2ad0 @attributes={:symbol=>"WFC", :exchange=>"NYSE", :currency=>"USD", :con_id=>10375, :right=>"", :include_expired=>false, :sec_type=>"STK", :last_trading_day=>"", :strike=>0.0, :local_symbol=>"WFC", :trading_class=>"WFC", :multiplier=>0, :primary_exchange=>"NYSE"}, @description="Wells Fargo", @contract_detail=# (...)}>> 
head :002 > w.con_id
 => 10375 
```
`IB::Contract.verify!` uses defaults defined  in the »contract_config«-file, sends a `:RequestContractData`-Message and **updates the contract in place**. 

##### verify! as switch
`Contract.verify!` returns the detected contract – or nil in case of _no match_. This enables its use in an if-then-else-branch.
```ruby
> softbank = IB::Stock.new symbol: 9984, currency: 'CHF' , primary_exchange: 'EBS'
> if softbank.verify!
>    IB::Limit.order contract: softbank, action: :buy, price: buy_price , size: order_size 
> else
>    logger.error { "Contract #{softbank.to_human}: something is wrong or missing " }
> end
```
#### Mutable -- Immutable
Sometimes this mutable approach has unexpected side-effects. If a contract is used as parameter when calling methods, any modification changes the object itself.

`Contract#Verify` and  `Contract#Essential` provide a copy of the contract and act as key for immutable usage.
## Contract#Essential
The primary goal for `Contract#Essential` is to provide a store-able representation of contracts. The method is aliased from `Contract#ToYaml`. It returns a new contract-object, containing any information required to use the contract-object to fetch market-prices, option-parameters or  historical data, as well as argument to place an order.
## Contract#Verify
`IB::Contract.verify` just sends the `:RequestContractData`-Message and provides any TWS-Response to the provided block. The `IB::Contract`-Object remains untouched. 
```ruby
 > w = nil; IB::Symbols::Stocks.wfc.verify{| c | w = c }      => 1 
 > w.to_human                                                 => "<Stock: WFC USD NYSE NYSE>" 
```
In its basic use `IB::Contract.verify` returns the number of processed Contracts.

If TWS returns multiple contracts, they are stored in `C.received[:ContractData]`  ([console](Console)-Environment) **and** are accessible in the provided block:
```ruby
> f =  Future.new symbol: 'DAX', expiry: 201806, exchange: 'DTB', currency: 'EUR'
 => #<IB::Future:0x00000000024d4020 @attributes={:symbol=>"DAX", :expiry=>"201806", :exchange=>"DTB", :currency=>"EUR", :created_at=>2018-03-27 20:48:34 +0000, :con_id=>0, :right=>"", :include_expired=>false, :sec_type=>"FUT"}> 
> dax_futures = []
> f.verify{|y| dax_futures << y}
 => 2 
> dax_futures.to_human
 => ["<Future: DAX  EUR>", "<Future: DAX  EUR>"] 
> dax_futures.multiplier
 => [25, 5] 
``` 

**_notice:_** `IB::Symbols::Options.ibm_lazy_strike` and `IB::Symbols::Options.ibm_lazy_strike` provide two lazy defined options returning corresponding options when used in `verify`. 


## Concurrent verifying of IB::Contracts
If a bunch of `IB::Contracts` should be verified, `verify!` can be called for each.
The entries are processed sequentially, which is slow.

`Contract.verify( thread: true )` just submits requests. It returns the receiver-thread. 

Assuming, a [watchlist](Watchlists) was setup
```ruby
> Symbols.allocate_collection :w1
> puts Symbols::W1.map(&:to_human).join ", "
<Stock: T USD>, <Stock: VZ USD>, <Stock: BMY USD>, <Stock: DE USD>, <Stock: KO USD>, <Stock: CAT USD>, <Stock: FL USD>, <Stock: IBM USD>, <Stock: K USD>, <Stock: GE USD>, <Stock: RH USD>
```
To verify all `IB::Contracts` asynchronous, just collect any thread into an array and join it.
```ruby
> verified_symbols = []
> Symbols::W1.map{|y| y.verify(thread: true){ |c| verified_symbols << c }}.join
 => => "1#<Thread:0x00007f0c841fd730@/home/ubuntu/workspace/ib-ruby/lib/models/gw/contract.rb:197 sleep>#<Thread:0x00007f0c841f7380@/home/ubuntu/workspace/ib-ruby/lib/models/gw/contract.rb:197 sleep>#<Thread:0x00007f0c841f4ef0@/home/ubuntu/workspace/ib-ruby/lib/models/gw/contract.rb:197 sleep>#<Thread:0x00007f0c841ee230@/home/ubuntu/workspace/ib-ruby/lib/models/gw/contract.rb:197 sleep>#<Thread:0x00007f0c841e7728@/home/ubuntu/workspace/ib-ruby/lib/models/gw/contract.rb:197 sleep>#<Thread:0x00007f0c841e52e8@/home/ubuntu/workspace/ib-ruby/lib/models/gw/contract.rb:197 run>#<Thread:0x00007f0c841dec18@/home/ubuntu/workspace/ib-ruby/lib/models/gw/contract.rb:197 sleep>#<Thread:0x00007f0c841dccb0@/home/ubuntu/workspace/ib-ruby/lib/models/gw/contract.rb:197 sleep>#<Thread:0x00007f0c841d6ab8@/home/ubuntu/workspace/ib-ruby/lib/models/gw/contract.rb:197 sleep>#<Thread:0x00007f0c841d4cb8@/home/ubuntu/workspace/ib-ruby/lib/models/gw/contract.rb:197 sleep>#<Thread:0x00007f0c841cecc8@/home/ubuntu/workspace/ib-ruby/lib/models/gw/contract.rb:197 run>" 
head :056 > 19:28:43 Got message 10 (IB::Messages::Incoming::ContractData)
> puts verified_symbols.to_human
<Stock: T USD NYSE>
<Stock: VZ USD NYSE>
<Stock: KO USD NYSE>
<Stock: DE USD NYSE>
<Stock: BMY USD NYSE>
<Stock: FL USD NYSE>
<Stock: IBM USD NYSE>
<Stock: K USD NYSE>
<Stock: CAT USD NYSE>
<Stock: RH USD NYSE>
<Stock: GE USD NYSE>
 => nil 

```

An efficient approach to fetch market-data without compromising exiting objects would be
```ruby
> market_data = IB::Symbols::W1.map{|y| y.essential}
> market_data.map{|c| c.market_price(thread: true)}.join
> puts market_data.sort_by( &:symbol).map{|c| [c.symbol, c.misc.to_f].join " -> "  }.join "\n"
BMY -> 54.05
CAT -> 129.99
DE -> 147.87
FL -> 50.88
GE -> 8.02
IBM -> 121.7
K -> 61.98
KO -> 50.3
RH -> 113.2
T -> 30.32
T -> 30.32
VZ -> 60.23
 => nil 

```
Please note, that its save to use the `IB::Symbols` contract directly. Modifiactions of `Contract#Misc` are fragile and not saved upon updating the contract through `IB::Symbols::{list}.add_contract`:
``` ruby
> Symbols::W1.map{|y| y.market_price( thread: true)}.join
> puts Symbols::W1.sort_by( &:symbol).map{|c| [c.symbol, c.misc.to_f].join " -> "  }.join "\n"
```
