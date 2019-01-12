In the program language `Ruby` objects are  mutable by default. Any Object can be changed at any time – anywhere.  Its the responsibility of the developer, to ensure that objects are only changed in a controlled manner.

#### The benifits of mutability

Take a [Order Prototype](Order-Prototypes)

```ruby
> o = Limit.order(action: :sell, price: 275, size: 10)
```
The created `IB::Order` can further fine adjusted and extended, i.e.
```ruby
> o.type =  :market
> o.conditions = [IB::TimeCondition.fabricate( ">=" , Date.today + 6 ) ] 
```
turns the original Limit-order in a Market-Order to be activated in a weeks time. 
But there are drawbacks.

The following code fails
```ruby
> accounts =  G.active_accounts             # get an Array of accounts
> c =  Straddle.build from Symbols::Index.asx, strike: 5600, expiry: 201903 
> o =  Limit.order(action: :sell, price: 275, size: 0)
> buchwert =-> (a){a.simple_account_data_scan( /NetLiquidation$/).pop.value.to_f }

> accounts.each do | account|
>    size = if o.total_quantity.zero? 
>              buchwert[account] * 0.2 / o.limit_price
>           else
>              o.total_quantity
>           end
>    o.total_quantity = size
>    account.place  contract: c, order: o
>  end
```
Any order carries the same `total_quantity` value, as its value is set based on the first calculation.

__Its imperative to create an new Order-Object on each iteration which is used in `place`.__

If no conditions or algo's are used, its simply
```ruby
> accounts =  G.active_accounts             # get an Array of accounts
> c =  Straddle.build from Symbols::Index.asx, strike: 5600, expiry: 201903 
> o =  Limit.order(action: :sell, price: 275, size: 0)
> buchwert =-> (a){a.simple_account_data_scan( /NetLiquidation$/).pop.value.to_f }

> accounts.each do | account|
>    size = if o.total_quantity.zero? 
>              buchwert[account] * 0.2 / o.limit_price
>           else
>              o.total_quantity
>           end
>    order =  IB::Order.new o.attributes.merge( total_quantity: size)
>    account.place  contract: c, order: order
>  end
```