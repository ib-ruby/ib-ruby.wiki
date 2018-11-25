Since TWS version 950 _last_trading_day_ is used instead of _expiry_. [IB-Release Notes](https://www.interactivebrokers.com/en/index.php?f=13983). _real_expiration_date_ was added to contract-records.

**`IB-Ruby`** still uses `expiry` to query Options and Futures. However, the  `last_trading_day` directive is supported as well. `expiry` is addressed via `YYYYMMDD`, either as String or as Integer. `last_trading_day` is the String-representation of a `Date`-Object: `"YYYY-MM-DD"`. 

```ruby
> the_contract = IB::Symbols::Options.spy75
> the_contract.to_human                    => "<Option: SPY 201806 put 75.0 SMART USD>" 
> the_contract.last_trading_day            => "" 
> the_contract.verify!                     
> the_contract.last_trading_day            => "2018-06-15"

> spy =  IB::Option.new symbol: 'SPY', last_trading_day: "2018-06-15", right: :put, strike: 75
> spy.verify                               => 1 
> spy.to_human                             => "<Option: SPY 20180615 put 75.0 SMART USD>" 
``` 

```ruby
> IB::Option.new symbol: 'GE', strike: 15, expiry: 201901
```
covers all options expiring in January 2019. When requested ([Contract.verify](https://github.com/ib-ruby/ib-ruby/wiki/Contracts:-Creating-and-Verifying) )
 Call- and Put-options with a strike at 15$ are returned.

```ruby
> IB::Option.new( symbol: 'GE', strike: 15, expiry: 201901 ).verify do |option|
>     puts option.to_human => "<Option: GE 2019-01-18 call 15.0 SMART USD>" and "<Option: GE 2019-01-18 put 15.0 SMART USD>"
>     puts option.expiry   => "20190118" and "20190118"
>     puts option.last_trading_day  => "2019-01-18" and "2019-01-18"
> end 
```


**_Notice:_** When a new query should be based on a previous queried contract, `last_trading_day`, `con_id`, `local_symbol` and `contract_detail` have to be resetted. `Contract.essential` removes `expiry`, `last_trading_day` and `contact_detail`
```ruby
> o= IB::Symbols::Options.ge20.verify!.essential
 => #<IB::Option:0x00007f51740fddc8 @attributes={:symbol=>"GE", :con_id=>288135862, :exchange=>"SMART", :currency=>"USD", :strike=>13.0, :local_symbol=>"GE    190118C00013000", :multiplier=>100, :trading_class=>"GE", :right=>"C", :sec_type=>"OPT", :created_at=>2018-11-25 06:01:07 +0000, :include_expired=>false}, @description="General Electric 20 Call 2019-01"> 
>  o.con_id = 0; o.local_symbol = ''
>  o.to_human   =>  => "<Option: GE 20190118 call 13.0 SMART USD>" 
>  o.verify{| c | puts c.to_human } 
<Option: GE 20190118 call 13.0 SMART USD>
<Option: GE 20200117 call 13.0 SMART USD>
<Option: GE 20181221 call 13.0 SMART USD>
<Option: GE 20190315 call 13.0 SMART USD>
<Option: GE 20190621 call 13.0 SMART USD>
<Option: GE 20181123 call 13.0 SMART USD>
<Option: GE 20181130 call 13.0 SMART USD>
<Option: GE 20181207 call 13.0 SMART USD>
<Option: GE 20181214 call 13.0 SMART USD>
<Option: GE 20181228 call 13.0 SMART USD>


