# Spread Prototypes 

As for [Order-Prototypes](Order-Prototypes) `Spread-Prototypes` are provided to ease the definition of *complex-positions*. `Spread-Prototypes`automate the creation of `IB::Spread`-Contracts.
`IB-Spread`s provide `#add_leg`and `#remove_leg` methods, to be used, for example, to roll an option:
```ruby
> account =  G.active_accounts.first
> o1 = Option.new( symbol: 'DAI', exchange: 'DTB', currency: 'EUR', strike: 50, expiry: 20181221, right: :put)
> o2 =  o1.essential; o2.expiry = 201902
> s =  IB::Spread.new
> s.add_leg o1, action: :buy
> s.add_leg o2, action: :sell
> s.legs.to_human
 => ["<Option: DAI 20181221 put 50.0 DTB EUR>", "<Option: DAI 20190215 put 50.0 DTB EUR>"] 
> s.combo_legs.to_human
 => ["<ComboLeg: buy 1 con_id 299669864 at DTB>", "<ComboLeg: sell 1 con_id 342146619 at DTB>"] 
> s.currency = 'EUR'; s.symbol = 'DAI'; s.exchange = 'DTB' 
> account.preview order: Limit.order( action: :buy, size: 10, price: 3.5 ), contract: s
   => {:init_margin=>0.993409e5, :maint_margin=>0.9620193e5, :equity_with_loan=>0.95495394e6, :commission=>0.22e2, :commission_currency=>"EUR", :warning=>""} 
  
``` 
Spread-Prototypes are designed to ease the definition  of such spreads. They yield `IB::Spreads`, which can be modified further using `#add_leg( contract [, action:, weight:, ratio:])` and `#remove_leg( contract )`

## Straddle
`IB::Straddle` simplifies the construction of the most common Combo

```ruby
 > spx= IB::Straddle.fabricate IB::Option.new( symbol: 'SPX', exchange: 'CBOE', strike: 2400, expiry: 201903, trading_class: 'SPX', right: :put)
 > spx.to_human
 => "<Straddle SPX(2400.0)[Mar 2019]>"
 > spx.legs.to_human
 => ["<Option: SPX 20190314 put 2400.0 CBOE USD>", "<Option: SPX 20190314 call 2400.0 CBOE USD>"] 

# or
 > spy = IB::Straddle.build from: IB::Symbols::Index.spx, 
                            strike: 2400, 
                            expiry: 201903, 
                            trading_class: 'SPX'
 > spx == spy
 => true 
```

`IB::Straddle.fabricate` and `IB::Straddle.build` create a `IB::Spread`-Contract Object which can be used in [watchlists](../Watchlists) or`place_order`
```
the_order =  Limit.order size: 3, action: :sell, price: 245
G.active_accounts.first.place order: the_order, contract: spy
```

## Strangle

`IB::Strangle` simplifies the definition of Strangles. An Underlying is required (Index, Future, Stock).
Compared to `IB::Straddles` the strike is split to `:p` and `:c`

```ruby
the_strangle = IB::Strangle.build from: IB::Symbols::Index.stoxx, c: 3000, p: 3200, expiry: 201903
the_strangle.to_human
 => "<Strangle Estx50(3200.0,3000.0)[Mar 2019]>
```
It does not matter, if a regular or an inverse Strangle should be build. 

## Calendar
As Straddles, Calandar-Spreads are build either form a Sample or »in situ« using Underlying, strike, front + back-month. To Buy an Calandar-Spread means: **The front month is sold!**

```ruby
calendar = IB::Calendar.build from: IB::Symbols::Index.stoxx, strike: 3000, 
                              front: 201812, back: 201903,
                              trading_class: 'OESX'
calendar.to_human
 => "<Calendar Estx50 put(3000.0)[-1 :Dec 2018 |+|1 :Mar 2019  >" 

```
builds a put Calendar-Spread, selling the front-month and buying the back-month. 

Alternatively the Spread can be defined relative to a master-option:
```ruby
master = calendar.legs.first   # front-option
m_calendar = IB::Calendar.fabricate master, back: 201903
m_calendar.to_human
 => "<Calendar ESTX50 put(3000.0)[-1 :Dec 2018 |+|1 :Mar 2019  >" 
m.calendar.combo_legs == calendar.combo_legs
 => true
```
#### Rolling of Futures
In __fabricate-Mode__ the Calendar-Spread can be used to roll Futures:
```ruby
> calendar =  IB::Calendar.fabricate IB::Symbols::Futures.zn, back: '3m'
> calendar.to_human 
		"<Calendar ZN none(0.0)[-1 :Dec 2018 |+|1 :Mar 2019  >" 
# or
> zn = Symbols::Futures.zn; zn.expiry = 201906
> ii=  IB::Calendar.fabricate zn, '-3m'
> ii.to_human
 => "<Calendar ZN none(0.0)[1 :Jun 2019 |+|-1 :Mar 2019  >" 


```


## Vertical
Verticals are defined as straightforward
```ruby
# using build
the_v = IB::Vertical.build from: IB::Symbols::Index.stoxx, buy: 3200, sell: 3000 
the_v.to_human
 => "<Vertical Estx50 put(1 :3200.0 |+|-1 :3000.0  )[Dec 2018]>" 
# or in _fabricate-mode_
new_v = IB::Vertical.fabricate sell: the_v.legs.first, buy: 2400 
new_v.to_human
 => "<Vertical ESTX50 put(-1 :3200.0 |+|1 :2400.0  )[Dec 2018]>"
```