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
> c = Stock.new symbol: "GE"
 => #<IB::Stock:0x00007fbb5c0d0b00 @attributes={:symbol=>"GE", :created_at=>2018-03-27 20:35:58 +0000, :con_id=>0, :right=>"", :exchange=>"SMART", :include_expired=>false, :sec_type=>"STK", :currency=>"USD"}> 
> c.verify
20:36:06.714 Got message 10 (IB::Messages::Incoming::ContractData)
I, [2018-03-27T20:36:06.715554 #26888]  INFO -- : <Stock: GE USD>
20:36:06.716 Got message 52 (IB::Messages::Incoming::ContractDataEnd)
I, [2018-03-27T20:36:06.716575 #26888]  INFO -- : <ContractDataEnd: request_id 43 >
 => 1 
> print c.to_human
<Stock: GE USD>  
> c.con_id
 => 7516 
```
Verify uses defaults defined  in the »contract_config«-file and sends a :RequestContractData-Message and updates the defined contract in place. 

**Contract#verify returns the number of detected contracts and modifies the contract-object**

Multiple Contracts are stored in _IB::Connection.current.received[:ContractData]_  (if received is active) **and** are accessible in an optional block:
```ruby
> f =  Future.new symbol: 'DAX', expiry: 201806, exchange: 'DTB', currency: 'EUR'
 => #<IB::Future:0x00000000024d4020 @attributes={:symbol=>"DAX", :expiry=>"201806", :exchange=>"DTB", :currency=>"EUR", :created_at=>2018-03-27 20:48:34 +0000, :con_id=>0, :right=>"", :include_expired=>false, :sec_type=>"FUT"}> 
> dax_futures = []
> f.verify{|y| dax_futures << y}
(...)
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
> if softbank.verify
>    IB::Limit.order contract: softbank, action: :buy, price: buy_price , size: order_size 
> else
>    logger.error { "Contract #{softbank.to_human}: something is wrong or missing " }
> end
```
### Renewed usage of #verify
If sufficient information is present in the IB::Contract-Object, verify does not query the TWS-Database. It instantly aborts (returning  '1' :true). The Object is unchanged. Essential attributes are:
 
  :con_id, :last_trading_day, :symbol, :contract_details

If these are present, a reassignment of an attribute may lead to unexpected behavior. However, #reset_attributes corrects that.
```ruby
> softbank = IB::Stock.new symbol: 9984, currency: 'JPY' 
 => #<IB::Stock:0x0000000003206d10 @attributes={:symbol=>"9984", :currency=>"JPY", :con_id=>0, :exchange=>"SMART", ... } 
> softbank.verify     => 1 
> softbank.con_id     => 14019490 
> softbank.currency =  'EUR'
> softbank.verify     => 1 
> softbank.con_id     => 14019490    # unchanged
> softbank.reset_attributes; softbank.currency = 'EUR' 
> softbank.verify
Not a valid Contract :: <Stock: 9984 EUR>
```
For further details using [Expiry-&-LastTradingDate](https://github.com/ib-ruby/ib-ruby/wiki/Contracts:-Using-Expiry-&-LastTradingDay) of option- and future contracts, please refer to the [wiki page](https://github.com/ib-ruby/ib-ruby/wiki/Contracts:-Using-Expiry-&-LastTradingDay).

If the [Gateway](https://github.com/ib-ruby/ib-ruby/wiki/Gateway) is used, the _received_-Array is absent. Instead advisor.contracts can be used to store returned contracts. The array can accessed thread-safe, which is required due to the asynchronous behavior of the tws-server.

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


