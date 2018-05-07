Contracts are defined by several attributes, depending on the security-type and additional requirements requested by exchanges. 

| Security | Necessary Attributes | Default Attributes | Sometimes Required Attributes |
| ------------------ | --------------------- | -------------------- | ----------------- |
| Stocks             | Symbol, Exchange, Currency      | Exchange: SMART, Currency: USD   | PrimaryExchange |
| Forex              | (+)                             | Exchange: IDEALPRO     |                 |
| Future             | (+) Expiry                      |              | Multiplier      |
| Option             | (+) Strike, Right               |              | Multiplier      |

Default values are defined in 
> (ib-ruby-root)/contract_config.yml

One can never be sure, if provided attributes are still valid, either because the IB-database changed or the asset simply changed trading-places or trading-requirements, leading in a trade in an unexpected asset or other unintended behaviour.

To ease the process of verification of given contract-attributes, a handy »verify« method is provided.
```ruby
 > w =  IB::Symbols::Stocks.wfc
 > w.con_id
 => 0 
 > w.verify!
 => #<IB::Stock:0x0000000003ac2ad0 @attributes={:symbol=>"WFC", :exchange=>"NYSE", :currency=>"USD", :con_id=>10375, :right=>"", :include_expired=>false, :sec_type=>"STK", :last_trading_day=>"", :strike=>0.0, :local_symbol=>"WFC", :trading_class=>"WFC", :multiplier=>0, :primary_exchange=>"NYSE"}, @description="Wells Fargo", @contract_detail=# (...)}>> 
head :002 > w.con_id
 => 10375 
```
`IB::Contract.verify!` uses defaults defined  in the »contract_config«-file and sends a `:RequestContractData`-Message and updates the defined contract in place. 

`IB::Contract.verify` just sends the `:RequestContractData`-Message and provides any TWS-Response to the provided block. The `IB::Contract`-Object remains untouched. 
```ruby
 > w = nil
 > IB::Symbols::Stocks.wfc.verify{| c | w = c } 
 => 1 
 > w.to_human
 => "<Stock: WFC USD NYSE NYSE>" 
```
`IB::Contract.verify` returns the number of processed Contracts.

If TWS returns multiple contracts, they are stored in _IB::Connection.current.received[:ContractData]_  (if received is active) **and** are accessible in the provided block:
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
### Contract#verify may be used as switch
Contract_verify returns the count of detected contracts in the IB-Database. This enables its use in an if-then-else-branch.
```ruby
> softbank = IB::Stock.new symbol: 9984, currency: 'CHF' , primary_exchange:'EBS'
> if softbank.verify!
>    IB::Limit.order contract: softbank, action: :buy, price: buy_price , size: order_size 
> else
>    logger.error { "Contract #{softbank.to_human}: something is wrong or missing " }
> end
```
## thread-safe Update of Contract-Information
If needed  **`IB-Ruby`** provides a mutex encapsulated environment via [IB-Gateway](gateway).


```
> ge = Option.new symbol: 'GE', strike: 15, expiry: 201901
## thread safe approach
> ge.verify{|y| G.for_selected_account(G.advisor){ |advisor| advisor.contracts.update_or_create y } }
## not thread safe!
> ge.verify{|y| G.advisor.contracts << y }
 => 2 
> G.advisor.contracts.to_human
 => ["<Option: GE 2019-01-18 call 15.0 SMART USD>", "<Option: GE 2019-01-18 put 15.0 SMART USD>"] 
```


