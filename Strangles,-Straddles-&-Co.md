## Straddle
`IB::Straddle` simplifies the construction of the most common Combo
 
**`IB-Ruby`** handles complex Contracts (Combos) via  `IB::Bags` and has some predefined `IB::Symbols`

```
IB::Symbols::Combo.stoxx_straddle: 
         Bag.new( symbol: 'Estx50',  exchange: 'DTB', legs:
	          [  ComboLeg.new( con_id: 57503754 , action: :buy, exchange: 'DTB', ratio: 1),   
                     ComboLeg.new( con_id: 57503852,  action: :buy, exchange: 'DTB', ratio: 1 ) ], 
	           description: 'EuroStoxxStraddle(3000)[Dez 2018]' 
```
This is not very confortable and difficult to remember.

`IB::Straddle` defines Combo-Contracts via  'underlying', 'strike' and 'expiry' or by providing a blue-print for the legs. It verificates the validity of the proposed legs and associates proper `combo_legs` to the `IB::Contract`

```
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

```
the_strangle = IB::Strangle.new underlying: IB::Symbols::Index.stoxx, c: 3000, p: 3200 
the_strangle.to_human
 => "<Strangle Estx50(3200.0,3000.0)[Dec 2018]>
```
It does not matter, if a regular or an inverse Strangle should be build. 