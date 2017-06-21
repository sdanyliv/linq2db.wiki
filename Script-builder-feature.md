Thinking about this many months and possible it can be useful for users that creates reports or complex queries.
Main idea to create API that helps writing SQL scripts using fluent syntax. 

### Benefits
* Compile-time syntax check
* Retrieving many recordsets at same time
* May be reused for LoadWith functionality (when properly written AST support)

There is proposed sample of ScriptBuilder class usage (nonworking but compilable):

```c#
[TestFixture]
public class ScriptBuilderTests
{
    public class OrderDetailAggregation
    {
        public DateTime BasedOn     { get; set; }
        public int      OrderID     { get; set; }
        public decimal  UnitPrice   { get; set; }
        public float    MaxDisconut { get; set; }
        public float    MinDisconut { get; set; }
    }


    [Test]
    public void SampleOrderWithDetails()
    {
        var northwindDb = new NorthwindDB();

        // result variables
        List<Order> orders;
        List<OrderDetailAggregation> aggregation;

        // declared in sql
        SqlVariable<DateTime> startDate;

        SqlBuilder.StartScript(northwindDb)
            .DeclareVar("startDate", out startDate)
            .Set(startDate, db => Sql.CurrentTimestamp.AddDays(-10))
            .___
            .__("Fetching orders")
            .ResultSet(db => db.Orders.Where(o => o.OrderDate <= startDate.Value), r => orders = r.ToList())
            .___
            .__("Fetching details aggregation")
            .ResultSet(db =>
                    from od in db.OrderDetails
                    join order in db.Orders on od.OrderID equals order.OrderID
                    where order.OrderDate <= startDate
                    group od by od.OrderID
                    into g
                    select new OrderDetailAggregation
                    {
                        BasedOn     = startDate.Value,
                        OrderID     = g.Key,
                        UnitPrice   = g.Sum(d => d.UnitPrice),
                        MaxDisconut = g.Max(d => d.Discount),
                        MinDisconut = g.Min(d => d.Discount)
                    },
                r => aggregation = r.ToList())
            .Execute();
    }

    [Test]
    public void SampleOrderWithDetailsUsingTempTable()
    {
        var northwindDb = new NorthwindDB();

        // result variables
        List<Order> orders;
        List<OrderDetailAggregation> aggregation;

        // declared in sql
        SqlVariable<DateTime> startDate;
        ITable<int> orderIds;

        SqlBuilder.StartScript(northwindDb)
            .DeclareVar("startDate", out startDate)
            .Set(startDate, db => Sql.CurrentTimestamp.AddDays(-10))
            .___
            .__("Fetching order Id's into temp table")
            .InsertIntoTemp(db => db.Orders.Where(o => o.OrderDate <= startDate.Value).Select(o => o.OrderID), "#ids", out orderIds)
            .___
            .__("Fetching orders")
            .ResultSet(db => db.Orders.Where(o => orderIds.Contains(o.OrderID)), r => orders = r.ToList())
            .___
            .__("Fetching details aggregation")
            .ResultSet(db =>
                    from od in db.OrderDetails
                    where orderIds.Contains(od.OrderID)
                    group od by od.OrderID
                    into g
                    select new OrderDetailAggregation
                    {
                        BasedOn     = startDate.Value,
                        OrderID     = g.Key,
                        UnitPrice   = g.Sum(d => d.UnitPrice),
                        MaxDisconut = g.Max(d => d.Discount),
                        MinDisconut = g.Min(d => d.Discount)
                    },
                r => aggregation = r.ToList())
            .Execute();
    }
}
```

### Many questions here
* Should we support IQueryable - in that case manipulations become allowed for last recordset. Questionable, here we need some sophisticated predicate propagation and many many non-trivial things. 
* No idea how to parametrise scripts for reusing (compiled scripts?)
* No idea how to concat scripts (maybe not needed)
* _TBD_
