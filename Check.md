# Check

## Property-based testing

```
Check.That<String, String>((x, y) => (x + y).EndsWith(y));
Check.That((String x, String y) => (x + y).StartsWith(x));
Check.That((String x) => x + "" == x);
Check.For("").And<String>().That(String.Equals);
Check.That((int x) => Math.Abs(x) >= 0, TestData.StdInts.Where(x => x != int.MinValue));
Check.That((int x) => Math.Abs(x) == x, Seq.Of(int.MinValue));
Check.That((double x, double y) => (x / y) * y == x, TestData.RndDoubles, TestData.RndDoubles.Where(x != 0.0));
Check.That((int x) => x + 0 == x);
Check.That((int x) => 0 + x == x);
Check.AdditionIdentity<int>(0);

var customerStream = TestData.Gen(TestData.StdInts,
	TestData.RndStrings,
	TestData.RndGuids,
	(i, s, g) => new Customer
	{
		Id = i.Next(),
		FirstName = s.Next(),
		LastName = s.Next(),
		AltId = g.Next(),
		PhoneNumber = s.Next(),
		Email = s.Next()
	});

Check.SetTestData<Customer>(customerStream);

Check.That((Customer c) => );
```