Since TWS version 950 _last_trading_day_ is used instead of _expiry_. [IB-Release Notes](https://www.interactivebrokers.com/en/index.php?f=13983). _real_expiration_date_ was added to contract-records.

IB-Ruby still uses `expiry` to query Options and Futures. However, the  `last_trading_day` directive is supported as well. `expiry` is addressed via `YYYYMMDD`, either as String or as Integer. `last_trading_day` is the String-representation of a `Date`-Object: `"YYYY-MM-DD"`. 

```ruby
> the_contract = IB::Symbols::Options.spy75
> the_contract.to_human                    => "<Option: SPY 201806 put 75.0 SMART USD>" 
> the_contract.last_trading_day            => "" 
> the_contract.verify                      => 1
> the_contract.last_trading_day            => "2018-06-15"

> spy =  IB::Option.new symbol: 'SPY', last_trading_day: "2018-06-15", right: :put, strike: 75
> spy.verify                               => 1 
> spy.to_human                             => "<Option: SPY 20180615 put 75.0 SMART USD>" 
``` 

```ruby
> IB::Option.new symbol: 'GE', strike: 15, expiry: 201901
```
covers all options which expire in January 2019. When requested (either by `send_message(:RequestContractDetails)` or 
using the [#verify](https://github.com/ib-ruby/ib-ruby/wiki/Contracts:-Creating-and-Verifying) method of `IB::Contract` Call- and Put-options with a strike of 15$ which expire in January 2019 are returned.

```ruby
> ge_options = []; 
> IB::Option.new( symbol: 'GE', strike: 15, expiry: 201901).verify{|y| ge_options << y }
> ge_options.to_human
 => ["<Option: GE 2019-01-18 call 15.0 SMART USD>", "<Option: GE 2019-01-18 put 15.0 SMART USD>"] 
> ge_options.expiry
 => ["20190118", "20190118"] 
> ge.options.last_trading_day
 => ["2019-01-18", "2019-01-18"]
```


When a new query should be based on a previous queried contract, _last_trading_day_, _con_id_ and _contract_detail_ are to be set to nil. To ease this process, _Contract#reset_attributes_ is defined

```ruby
> g =  ge_options.first
> g.reset_attributes
> g.expiry = 201903    # a number or a string is accepted
> g.verify
Not a valid Contract :: <Option: GE 201903 call 15.0 SMART USD> 
 => 0 
``` 
There is no corresponding option expiring in march.


