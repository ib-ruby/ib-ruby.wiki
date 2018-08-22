**IB** promises

> The Activity Flex Queries page lets you create highly customized report templates for activity statements.
> You
> * specify which fields you want to view,
> * the time period you want the report to cover, 
> * the order in which you want the fields to display.

> You can create multiple Flex Queries with different fields for each statement. 

> Saved Flex Queries are available for the four previous calendar years and from the start of the current calendar year. 
> [(Full Text)](https://www.interactivebrokers.com/en/software/am/am/reports/activityflexqueries.htm)

**IB-Ruby** ships with a parsing-skript to take advantage of this feature.

Assuming you defined a very simple query, like: 
> List any Trade of the previous trading day on any account,

Upon saving the QueryRequest, IB provides you with a proper QueryId:  323860

Then you have to activate a token: 22669341524910793635650 

and you are done.

We open the [Console](console)

```
pp IB::Flex.new( token: 22669341524910793635650 , query_id: 323860, verbose: true, return_hash: 1).run
# the request may take some time 
{:FlexQueryResponse=>
  [{:queryName=>"DefaultTrades", :type=>"AF"},
   {:FlexStatements=>
     [{:count=>"4"},
      {:FlexStatement=>
        [{:accountId=>"U1xxxxx46",
          :fromDate=>"20180821",
          :toDate=>"20180821",
          :period=>"LastBusinessDay",
          :whenGenerated=>"20180822;093235"},
         {:Trades=>nil}]},
      (...)
      {:FlexStatement=>
        [{:accountId=>"Uxxxx0",
          :fromDate=>"20180821",
          :toDate=>"20180821",
          :period=>"LastBusinessDay",
          :whenGenerated=>"20180822;093235"},
         {:Trades=>nil}]}]}]}
```
There were no trades, but we can demonstrate some features
```
> q1 = IB::Flex.new( token: 22669341524910793635650 , query_id: 323860).run
(...)

> q1.class
 => Ox::Element 
```
Without converting to a Hash, the script returns an [Ox::Element](/ohler55/ox/blob/master/lib/ox/element.rb), which can further analyzed.
```
> q1.nodes.value
 => ["FlexStatements"] 
> q1.FlexStatements.attributes
 => {:count=>"4"} 
> q1.FlexStatements.count.to_i
 => 4 
> q1.FlexStatements.nodes.value
 => ["FlexStatement", "FlexStatement", "FlexStatement", "FlexStatement"]
> q1.FlexStatements.FlexStatement
 => #<Ox::Element:0x0000000001f1fad0 @value="FlexStatement", @attributes={:accountId=>"U180146", :fromDate=>"20180821", :toDate=>"20180821", :period=>"LastBusinessDay", :whenGenerated=>"20180822;094902"}, @nodes=[#<Ox::Element:0x0000000001f1f918 @value="Trades", @nodes=[]>]>
> q1.FlexStatements.nodes.accountId
 => ["U180146", "U510115", "U797314", "U811510"] 
```
More options to analyse the xml-tree are specified on the [Ox Project Page](/ohler55/ox)

## Multible Queries
Once **IB::Flex** is initialized with a token, subsequent queries can be submitted just by the `query_id`
```
> pp IB::Flex.new(  query_id: 323860, return_hash: true, ).run
{:FlexStatementResponse=>
  [{:timestamp=>"22 August, 2018 11:32 AM EDT"},
   {:Status=>"Warn"},
   {:ErrorCode=>"1019"},
   {:ErrorMessage=>
     "Statement generation in progress. Please try again shortly."}]}
 => {:FlexStatementResponse=>[{:timestamp=>"22 August, 2018 11:32 AM EDT"}, {:Status=>"Warn"}, {:ErrorCode=>"1019"}, {:ErrorMessage=>"Statement generation in progress. Please try again shortly."}]} 

```
The Flex-Query-Server does complain about the complexity of the query, not a missing token!