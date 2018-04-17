Since TWS version 950 _last_trading_day_ is used instead of _expiry_. [IB-Release Notes](https://www.interactivebrokers.com/en/index.php?f=13983). _real_expiration_date_ was added to contract-records.

IB-Ruby still uses _expiry_ to query Options and Futures. 

```ruby
> IB::Option.new symbol: 'GE', strike: 15, expiry: 201901
```
covers all options which expire in January 2019. When requested (either by send_message(:RequestContractDetails) or 
using the [#verify](https://github.com/ib-ruby/ib-ruby/wiki/Contracts:-Creating-and-Verifying) method of IB-contract Call- and Put-options with a strike of 15$ which expire in January 2019 are returned.

```ruby
> go = [];  IB::Option.new( symbol: 'GE', strike: 15, expiry: 201901).verify{|y| go << y }
> go.to_human
 => ["<Option: GE 2019-01-18 call 15.0 SMART USD>", "<Option: GE 2019-01-18 put 15.0 SMART USD>"] 
> go.expiry
 => ["20190118", "20190118"] 
> go.last_trading_day
 => ["2019-01-18", "2019-01-18"]
# expiry is not included in attributes of the queried contract
> go.map{|y| y.attributes[:expiry]}
 => [nil, nil] 
```

When a new query should be based on a previous queried contract, _last_trading_day_, _con_id_ and _contract_detail_ are to be set to nil. To ease this process, _Contract#reset_attributes_ is defined

```ruby
> g =  go.first
> g.reset_attributes
> g.expiry = 201903    # a number or a string is accepted
> g.verify
Not a valid Contract :: <Option: GE 201903 call 15.0 SMART USD> 
 => 0 
``` 
There is no corresponding option expiring in march.


