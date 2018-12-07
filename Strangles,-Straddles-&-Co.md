**DEPRECIATED** 

Instead of a representation with specialized Contracts, IB::Spreads will be created out of Spread-Prototypes. Some Code is present in the Spread-Prototype Branch
## Straddle
`IB::Straddle` simplifies the construction of the most common Combo
 
**`IB-Ruby`** handles complex Contracts (Combos) via  `IB::Bags` and has some predefined `IB::Symbols`

```ruby
IB::Symbols::Combo.stoxx_straddle: 
         Bag.new( symbol: 'Estx50',  exchange: 'DTB', legs:
	          [  ComboLeg.new( con_id: 57503754 , action: :buy, exchange: 'DTB', ratio: 1),   
                     ComboLeg.new( con_id: 57503852,  action: :buy, exchange: 'DTB', ratio: 1 ) ], 
	           description: 'EuroStoxxStraddle(3000)[Dez 2018]' 
```
This is not very confortable and difficult to remember.

`IB::Straddle` defines Combo-Contracts via  'underlying', 'strike' and 'expiry' or by providing a blue-print for the legs. It verificates the validity of the proposed legs and associates proper `combo_legs` to the `IB::Contract`

```ruby
the_straddle =  IB::Straddle.new underlying: IB::Symbols::Index.stoxx, 
                                 strike: 3000, 
                                 expiry: 201812
# or
the_straddle = IB::Straddle.new IB::Option.new( symbol: :Estx50, strike: 3000, expiry: 201812)

the_straddle.legs.to_human
 => ["<Option: ESTX50 20181221 call 3000.0 DTB EUR>", "<Option: ESTX50 20181221 put 3000.0 DTB EUR>"] 
the_straddle.description
 => "<Straddle Estx50(3000.0)[Dec 2018]>" 
```
`IB::Straddle` shares the `sec_type`Attribute with `IB::Bag` and thus can be used as contract in [watchlists](../Watchlists) or`place_order`
```
the_order =  Limit.order( size: 3, action: :sell, price: 245, 
                          contract: the_straddle )
G.active_accounts.first.place_order order: the_order
```

## Strangle

`IB::Strangle` simplifies the definition of Strangles. An Underlying is required (Index, Future, Stock).
Compared to `IB::Straddles` the strike is split to `:p` and `:c`

```ruby
the_strangle = IB::Strangle.new underlying: IB::Symbols::Index.stoxx, c: 3000, p: 3200 
the_strangle.to_human
 => "<Strangle Estx50(3200.0,3000.0)[Dec 2018]>
```
It does not matter, if a regular or an inverse Strangle should be build. 

## Calendar
As Straddles, Calandar-Spreads are build either form a Sample or »in situ« using Underlying, strike, front + back-month. To Buy an Calandar-Spread means: **The front month is sold!**

```ruby
calendar = IB::Calendar.new underlying: IB::Symbols::Index.stoxx, strike: 3000, 
                                        front: 201812, back: 201903
calendar.to_human
 => "<Calendar Estx50 put(3000.0)[-1 :Dec 2018 |+|1 :Mar 2019  >" 

```
builds a put Calendar-Spread, selling the front-month and buying the back-month. 

Alternatively the Spread can be defined relative to a master-option:
```ruby
master = calendar.legs.first   # front-option
m_calendar = IB::Calendar.new master, back: 201903
m_calendar.to_human
 => "<Calendar ESTX50 put(3000.0)[-1 :Dec 2018 |+|1 :Mar 2019  >" 
m.calendar.combo_legs == calendar.combo_legs
 => true
```
In __Master-Mode__ the Calendar-Spread can be used to roll Futures:
```ruby
> calendar =  IB::Calendar.new IB::Symbols::Futures.zn, back: '3m'
> calendar.to_human 
		"<Calendar ZN none(0.0)[-1 :Dec 2018 |+|1 :Mar 2019  >" 
> #or
> calendar =  IB::Calendar.new IB::Symbols::Futures.zn, front: 201903, back: '3m'
```


## Vertical
Verticals are defined as straightforward
```ruby
# in situ
the_v = IB::Vertical.new underlying: IB::Symbols::Index.stoxx, buy: 3200, sell: 3000 
the_v.to_human
 => "<Vertical Estx50 put(1 :3200.0 |+|-1 :3000.0  )[Dec 2018]>" 
# or by master
new_v = IB::Vertical.new sell: the_v.legs.first, buy: 2400 
new_v.to_human
 => "<Vertical ESTX50 put(-1 :3200.0 |+|1 :2400.0  )[Dec 2018]>"
```