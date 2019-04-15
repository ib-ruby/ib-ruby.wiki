Would it be nice to fetch EOD data of any contratct just by typing `contract.eod( :duration =>  '10 d') ?

This feature is included in the `Gateway` extension.

```
 contract =  IB::Symbols.Index.estx.verify!
 contract.eod( duration: '10 d' ) do | results |
    results.each{ |s| puts s.to_human }
 end
```
` contract.eod start: {a date}, to: {a date}, duration: { string }, what: { symbol}`
* The current date is assumed as `end_date`. Specify `contract.eod to: Date.new(year,month,day) ` otherwise
*  Instead of specifying the duration, the start_date can be specified: `contract.eod start: {some Date}, to: {some Date}
* The parameter `what`specifies the kind of received data. Its one of 
 > :trades, :midpoint, :bid, :ask, :bid_ask, :historical_volatility, :option_implied_volatility, :option_volume, :option_open_interest

``` ruby
Symbols::Index::stoxx.verify!.eod( duration: '10 d',  to: Date.today){|y| y.each{|z| puts z.to_human}}
   <Bar: 2019-04-01 wap 0.0 OHLC 3353.67 3390.98 3353.67 3385.38 trades 1750 vol 0>
   <Bar: 2019-04-02 wap 0.0 OHLC 3386.18 3402.77 3382.84 3395.7 trades 1729 vol 0>
   <Bar: 2019-04-03 wap 0.0 OHLC 3399.93 3435.9 3399.93 3435.56 trades 1733 vol 0>
   <Bar: 2019-04-04 wap 0.0 OHLC 3434.34 3449.44 3425.19 3441.93 trades 1680 vol 0>
   <Bar: 2019-04-05 wap 0.0 OHLC 3445.05 3453.01 3437.92 3447.47 trades 1677 vol 0>
   <Bar: 2019-04-08 wap 0.0 OHLC 3446.15 3447.08 3433.47 3438.06 trades 1648 vol 0>
   <Bar: 2019-04-09 wap 0.0 OHLC 3437.07 3450.69 3416.67 3417.22 trades 1710 vol 0>
   <Bar: 2019-04-10 wap 0.0 OHLC 3418.36 3435.32 3418.36 3424.65 trades 1670 vol 0>
   <Bar: 2019-04-11 wap 0.0 OHLC 3430.73 3442.25 3412.15 3435.34 trades 1773 vol 0>
   <Bar: 2019-04-12 wap 0.0 OHLC 3432.16 3454.77 3425.84 3447.83 trades 1715 vol 0>
```

### additional ressources

* Example section 
* documentation (sdoc -w2  --> eod)