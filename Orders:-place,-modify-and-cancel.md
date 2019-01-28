To place an order, basicly a `:PlaceOrder`- Message has to be transmitted

_(in bin/console.rb )_
```ruby
C.send_message :PlaceOrder, contract: IB::Symbols::Stocks.wfc , 
                            order: Limit.order( action: :buy, size: 100, price: 50 ),
                            local_id: C.next_local_id
```
TWS responses with `:OpenOrder` and `OrderStatus` messages. 

This message is used to place _and_ to modify orders.

## Connection
Plain vanilla __`IB-Ruby`__ provides handy `Connection#place_order` and `Connection#modify_order` methods.
```ruby
> the_order =  Limit.order action: :buy, size: 100, price: 50
> the_contract = IB::Symbols::Stocks.wfc 
> order_id = C.place_order the_order, the_contract 
# adjust the price and transmit the modification
> the_order.price = 51
> the_order.local_id = order_id
> C.modify_order the_order, the_contract
```
The response is stored in `Connection.received` 

(`C.received[:OpenOrder]`, `C.received[OrderStatus]`, `C.received[:Alert]` in `./console.rb`.)

The wiki page [place_the_order](place_the_order) covers this topic in detail

## Gateway
__`IB::Gateway`__ handles orders at the account-level. 

Order-Objects can establish a link to a contract, thus only one argument is needed to initiate the process.
### Preview and Place
> IB::Account.preview contract: {an IB::Contract} , order: { a IB::Order } 
>> returns a forcast for the action

> IB::Account.place contract: {an IB::Contract} , order: { a IB::Order } 
>> places the order and returns the `local_id'   

_(after executing bin/gateway.rb )_
```ruby
> the_order =  Limit.order action: :buy, size: 100, price: 45, 
                           contract: IB::Symbols::Stocks.wfc
> G.active_accounts[1].preview order: the_order  => {:init_margin=>0.9383838e5,
                                                     :maint_margin=>0.8545908e5, 
                                                     :equity_with_loan=>0.98950817e6, 
                                                     :commission=>0.1e1,    
                                                     :commission_currency=>"USD", :warning=>""} 
> G.active_accounts[1].place order: the_order    => {local_id}
```
If specified as part of an Order, in the order-process `IB::Contracts` are transmitted without any modification . If specified separately, the `IB::Contract` is proper verified and the price is adjusted to the `min_tick` requirements. The verified `IB::Contract` is stored in `Order.contract` and is thus available for a later inspection.

#### Locate Order 
After placing the Order, TWS adds `OrderState`-Records to the `IB::Order`-object. This is stored in `Account.orders` and can easily accessed via `Account.locate_order`.
> IB::Account.locate_order local_id:, perm_id:, con_id:, status: /ubmitted/ 
>> Gets the first order matching the criteria  
```ruby
> G.active_accounts[1].orders.to_human
 => ["<Order: LMT GTC buy 100 45.0 New #1/ from 3000/DU167349>",
     "<Order: LMT GTC buy 100.0 45.0 Submitted #1/693213230 from 3000/DU167349>"]
> G.active_accounts[1].locate_order( local_id: {local_id} ) &.limit_price
 => 0.45e2
> G.active_accounts[1].locate_order( con_id: {contract.con_id} ) &.limit_price
 => 0.45e2

```
### Modify
`Account.place` updates the `local_id`attribute of the transmitted `IB::Order`-object. 
To modify the order, just change the desired attributes call `Account.modify'
```ruby
> the_order.total_quantity = 600
 => 600 
> G.active_accounts[1].modify_order order: the_order
 => 1 
> G.active_accounts[1].orders.to_human
 => ["<Order: LMT GTC buy 600 45.0 New #1/ from 3000/DU167349>", 
     "<Order: LMT GTC buy 600.0 45.0 Submitted #1/693213230 from 3000/DU167349>"] 
```
#### Impossible Modification
If the TWS cannot process the desired modification, an `:Alert`-Message is fired

___Notice:___ According to the [Interactive Brokers Documentation](https://interactivebrokers.github.io/tws-api/modifying_orders.html), "_it is not generally recommended to try to change order fields aside from order price, size, and tif (for DAY -> IOC modifications). To change other parameters, it might be preferable to instead cancel the open order, and create a new one._"
 

_(continuing bin/gateway.rb )_
```ruby
> the_order.action =  :sell
> G.active_accounts[1].modify_order order: the_order 
> Got message 4 (IB::Messages::Incoming::Alert)
 ----------------105-----
TWS Error 105: Order being modified does not match original order
> G.active_accounts[1].orders.to_human
 => ["<Order: LMT GTC sell 600 45.0 New #1/ from 3000/DU167349>", 
     "<Order: LMT GTC buy 600.0 45.0 Rejected #1/693213230 from 3000/DU167349>"]  
```
The `Account.orders`-Array is updated, the last status (Rejected) is noticed, as the still active Order (buy).

### Canceling Orders
It is sufficient to transmit a `:CancelOrder`-Message with  `Order.local_id` as parameter.
TWS responses with an `OrderStatus` and an `:Alert`-Message 

The Gateway-Application updates the `Account.orders`-Array accordingly
```ruby
> G.cancel_order the_order.local_id
> Got message 3 (IB::Messages::Incoming::OrderStatus)
> Got message 4 (IB::Messages::Incoming::Alert)
 ----------------202-----

> G.active_accounts[1].orders.to_human
 => ["<Order: LMT GTC sell 600 45.0 New #1/ from 3000/DU167349>", 
     "<Order: LMT GTC buy 600.0 45.0 Cancelled #1/693213230 from 3000/DU167349>"] 
```
Now the order-record informs about the successfully canceled order.

#### The OrderState-History
The Gateway Application does some bookkeeping of `:OrderState`-Messages. 

_**note:** for details look into lib/ib/orderhandling.rb --> IB::Alert#AddOrderstateAlert_

 
The history of the order-process is stored in `Account.orders.order_states`
```ruby
puts G.active_accounts[1].orders.order_states.to_human.join("\n")
<OrderState: New #/ from  filled 0/0 at 0/0>
<OrderState: Submitted #1/693213230 from 3000 filled 0.0/600.0 at 0.0/0.0 why_held >
<OrderState: Rejected #1/693213230 from  warning 105: Order being modified does not match original order>
<OrderState: Cancelled #1/693213230 from 3000 filled 0.0/600.0 at 0.0/0.0 why_held >
```
The `Account.orders`-Array is fragile. Once an order is executed or canceled, its contents are outdated. 
`Gateway#update_orders` synchonizes the `Account.orders`-array
```ruby
> G.update_orders
> Got message 53 (IB::Messages::Incoming::OpenOrderEnd)
> puts G.active_accounts[1].orders.order_states.to_human.join("\n")
 => nil 

```
