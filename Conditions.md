Advanced Order Conditions are are quite helpful protecting from costly mistakes.
Unfortunaltely, the implementation thought the API is rather complicate ( see [Official Documentation](https://interactivebrokers.github.io/tws-api/order_conditions.html))

__`IB-Ruby`__ supports basic conditional ordering. Any conditions are associative, i.e. logically »and« linked. Manual overwrite is possible by setting `condition.conjunction_connection` to `:or`).

__Two Order-Options__ specify conditional orders globally:
```
Order.conditions_ignore_rth   = [ true | false ]
Order.conditions_cancel_order = [ true | false ]
```
(default for both: false)
### ConditionClasses
Conditions are simple IB::Models, they inherent from `IB::OrderCondition`. 
They are easily fabricated
```ruby
>   IB::TimeCondition     .fabricate ">=" , "20190312"     
>   IB::MarginCondition   .fabricate "<=" , "40%"
>   IB::PriceCondition    .fabricate Symbols::Futures.es ,">=" , 2340
>   IB::VolumeCondition   .fabricate Symbols::Stocks.msft, "<=" ,50
>   IB::ExecutionCondition.fabricate Symbols::Stocks.sie
>   IB::PercentChangeCondition.fabricate Symbols::Futures.zn, ">=" , "1%"
```

Conditions are simply added to the `order.conditions`-Array. Order-Prototypes can be used. Please be aware of TWS-Limitations:
> Conditional submission of orders is supported for Limit, Market, Relative and Snap order types only.
> Conditional cancelation of orders is supported for Limit order type only.

An Example: A Limitorder, which is active for 6 Days and is triggered, if the margin-cushion is below 40%
```ruby
> l = Limit.order price: 120, size: 100, action: :buy, 
      conditions: [ IB::MarginCondition.fabricate( "<=" , 40),  # or '40%'
                    IB::TimeCondition.fabricate( "<=" , Date.today + 6 ) ]  # one week
 
> G.active_accounts.first.preview order: l, contract: Symbols::Futures::zn
 => {:init_margin=>0.1646821e6, :maint_margin=>0.13594826e6, :equity_with_loan=>0.92892986e6, :commission=>0.162e3, :commission_currency=>"USD", :warning=>""}

```
`Price-`, `Volume-`, `PercentChange-` and `Execution-Conditions` require a link to a `IB::Contract`.

An Order, which shall be activated if any Order placed for Siemens-Shares is executed, but only if GE-Shares trade above 10$:
```ruby
> l = Limit.order price: 120, size: 1, action: :sell, 
      conditions: [ IB::PriceCondition.fabricate( IB::Stock.new( symbol: 'GE'), ">=" , 10 ),
                    IB::ExecutionCondition.fabricate( IB::Symbols::Stocks.sie )  ] 
> G.active_accounts.first.preview order: l, contract: Symbols::Futures::zn
 => {:init_margin=>0.4884629e5, :maint_margin=>0.4327962e5, :equity_with_loan=>0.92907e6, :commission=>0.162e1, :commission_currency=>"USD", :warning=>""} 
```
*notice:* If an `IB::Contract` is required, `con_id` and `primary_exchange` are transmitted. 