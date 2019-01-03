The Gateway Application organizes Complex Definitions  in [Watchlists](Watchlists). 

After placing an order, the complex position is maintained in `Account.focuses`
```ruby
> u = G.active_accounts.first
> hsi =  Straddle.build from: Symbols::Index.hsi, strike: 26000, expiry: 20190227
> IB::Symbols::Spreads.add_contract :hsi_feb, hsi
> u.place contract: hsi, order: Limit.order(action: :sell, size: 3. price: 2000)
> (after execution)
> u.organize_portfolio_positions IB::Symbols::Spreads
```
`Account.organize_portfolio_positions`  assigns `PortfolioValues` to `Account.focuses`.

>	#returns an hash where portfolio_positions are grouped into Watchlists.

>	#Watchlist => [  contract => [ portfoliopositon] , ... ] ]

which enables definition and management of `fake portfoliopositions`, representing the current status of the complex position.
```ruby
> spread_portfolio_value = Symbols::Spreads.hsi_feb.fake_portfolio_position user.focuses[Symbols::Spreads].to_h[Symbols::Spreads.hsi_feb]
> spread_portfolio_value.to_human
 => "<PortfolioValue: Pos=0 @ 1909.502;Value=-190950.21;PNL=39929.79 unrealized;<Straddle HSI(26000.0)[Feb 2019]>"
```
`Pos=0` indicates the fake-character of the `PortfolioValue'.


A manual access to the parameters of the spread is also possible:
```ruby
> u = G.active_accounts.first
> spreads = u.focuses[IB::Symbols::Spreads].to_h
> spreads[IB::Symbols::Spreads.hsi_feb].unrealized_pnl
 => [0.8773937e5, -0.4801695e5] 
> spreads[IB::Symbols::Spreads.hsi_feb].unrealized_pnl.sum.to_f
 => 39722.42 
```

### CRUD Cycle 

First we create a Complex Position and store it in a watchlist.
This Asset is then placed, modified, reversed and finally closed.

```ruby
> user =  G.active_account.first
> asset =  IB::Calendar.fabricate( IB::Symbols::Futures.zn, '3m') (see [Spread-Prototype](Strangles,-Straddles-%26-Co))
> order =  Limit.order( size: 2, price: -0.2, action: :sell)
>  # Start the circle
>  ## Create
>  IB::Symbols::Spreads.add_contract, :zn_calendar, asset  
>  ## Place  
> user.place order: order, contract: IB::Symbols::Spreads.zn_calendar 
>  ## Modify  
> order.price = -0.19
> user.modify order: order, contract: IB::Symbols::Spreads.zn_calendar
> ## Reverse 
> order.price = -0.25
> user.reverse order: order,  contract: IB::Symbols::Spreads.zn_calendar
> ## Close
> order.price = 0.14
> user.close order: order, contract: IB::Symbols::Spreads.zn_calendar
```
