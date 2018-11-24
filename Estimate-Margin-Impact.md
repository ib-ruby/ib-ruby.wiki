In the GUI-Version, the margin-impact of an order is displayed via »Order -> Preview«.


__`ÌB-Ruby-Gateway`__ keeps this methology.

Lets estimate the margin-impact of a limit-order for a S&P 500 Mini-Future

_( bin/gateway.rb )_
```ruby
> the_order =  Limit.order action: :buy, size: 2,  price: 2650
> the_user = G.active_accounts.first
> os = the_user.preview order: the_order, contract: Symbols::Futures.es
18:51:18 Got message 10 (IB::Messages::Incoming::ContractData)
18:51:18 Got message 52 (IB::Messages::Incoming::ContractDataEnd)
local_id 37
18:51:18 Got message 5 (IB::Messages::Incoming::OpenOrder)
 => {:init_margin=>0.5427889e5, :maint_margin=>0.475841e5, 
     :equity_with_loan=>0.91701458e6, 
     :commission=>0.41e1, :commission_currency=>"USD", :warning=>""} 
```

Behind the scene, the `what_if`-Flag on the `Limit.order` is set. Then the order is placed the usual way.
The response from the TWS is recognized through the `OpenOrder`-Message. Part of the Order-State-Model is returned.

To estimate the impact of the order, just add the margin-requirements to the `AccountValue`-item

```ruby
> the_user.account_values.key 
# (lists available keys)
> the_user.simple_account_data_scan( 'FullInitMarginReq').key
 => [:FullInitMarginReq, :"FullInitMarginReq-C", :"FullInitMarginReq-S"] 
> margin= G.active_accounts.first.simple_account_data_scan( 'FullInitMarginReq').value
 => ["36343.95", "15539.01", "20804.93"] 
```