Contracts are defined by several attributes, depending on the security-type and additional requirements requested by exchanges. 

| Security | Necessary Attributes | Default Attributes | Sometimes Required Attributes |
| ------------------ | --------------------- | -------------------- | ----------------- |
| Stocks             | Symbol, Exchange, Currency      | Exchange: SMART, Currency: USD   | PrimaryExchange |
| Forex              | (+)                             | Exchange: IDEALPRO     |                 |
| Future             | (+) Expiry                      |              | Multiplier      |
| Option             | (+) Strike, Right               |              | Multiplier      |

Default values are defined in 
> (ib-ruby-root)/contract_config.yml

One can never be sure, whether the IB-database has changed, leading in a trade in an unexpected asset.

To ease the process of verification of given contract-attributes,  IB-Ruby provides a handy »verify« method.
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
Verify uses defaults defined  in »contract_config«-file and sends a :RequestContractData-Message to the TWS and updates the defined contract. 

**it returns the number of detected contracts in the IB-Database**

If multiple Contracts are found in the IB-Database, they are stored in IB::Connection.current.recieved[:ContractData] **and** are provided as block by Contract#verify, too:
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



