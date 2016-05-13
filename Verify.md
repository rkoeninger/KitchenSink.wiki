# Verify/Extract

Use expression trees to examine object hierarchies:

```
() => c.Address.City == "springfield"
() => c != null && c.Address != null && c.Address.City != null && c.Address.City == "springfield"

whatever.Is(
	x => x.ContactInfo.All(y => y.Address.IsComplete()),
	x => x.FirstName,
	x => x.LastName
)

whatever.Get(x => new {
	PhoneNumber = x.ContactInfo.FirstOrDefault(y => y.Phone),
	FullName = x.FirstName + " " + x.LastName
})

whatever.Maybe(
	x => IfNotNull(x),
	() => IfNull()
)

Extract.From(someguy, p => p.Address.City)






x => x.Prop1
...
x =>
{
	Prop1Type p;
	if (x == null) return false;
	p = x.Prop1;
	if (p == null) return false;
	return true;
}

var returnLabel = Expression.Label(typeof(Boolean));
var returnFalse = Expression.Return(returnLabel, FalseExpr);
var returnTrue = Expression.Return(returnLabel, TrueExpr);
var equalsNull = (Expression e) => Expression.Equal(e, NullExpr);

Expression.Block(
	new [] { varExpr1 },
	Expression.IfThen(equalsNull(expr0), returnFalse),
	Expression.Assign(varExpr1, expr1),
	Expression.IfThen(equalsNull(expr1), returnFalse),
	returnTrue,
	Expression.Label(returnLabel)
)



x => x.Prop1.Prop2
...
x =>
{
	Prop1Type p;
	Prop2Type q;
	if (x == null) return false;
	p = x.Prop1;
	if (p == null) return false;
	q = p.Prop2;
	if (q == null) return false;
	return true;
}

var returnLabel = Expression.Label(typeof(Boolean));
var returnFalse = Expression.Return(returnLabel, FalseExpr);
var returnTrue = Expression.Return(returnLabel, TrueExpr);
var equalsNull = (Expression e) => Expression.Equal(e, NullExpr);

Expression.Block(
	new [] { varExpr1, varExpr2 },
	Expression.IfThen(equalsNull(expr0), returnFalse),
	Expression.Assign(varExpr1, expr1),
	Expression.IfThen(equalsNull(expr1), returnFalse),
	Expression.Assign(varExpr2, expr2),
	Expression.IfThen(equalsNull(expr2), returnFalse),
	returnTrue,
	Expression.Label(returnLabel)
)



x => x.ListProp.FirstOrDefault(y => y.Prop1 > 0).Prop2
...
x =>
{
	if (x == null) return false;
	var l = x.ListProp;
	if (l == null) return false;
	var a = x.FirstOrDefault(y =>
	{
		if (y == null) return false;
		var q = y.Prop1;
		if (q == null) return false;
		return true;
	});
	if (a == null) return false;
	var p = a.Prop2;
	if (p == null) return false;
	return true;
}

var returnLabel = Expression.Label(typeof(Boolean));
var returnFalse = Expression.Return(returnLabel, FalseExpr);
var returnTrue = Expression.Return(returnLabel, TrueExpr);
var equalsNull = (Expression e) => Expression.Equal(e, NullExpr);

Expression.Block(
	new [] { varExpr1, varExpr2, varExpr3 },
	Expression.IfThen(equalsNull(expr0), returnFalse),
	Expression.Assign(varExpr1, expr1),
	Expression.IfThen(equalsNull(expr1), returnFalse),
	Expression.Assign(varExpr2, expr2),
	Expression.IfThen(equalsNull(expr2), returnFalse),
	Expression.Assign(varExpr3, expr3),
	Expression.IfThen(equalsNull(expr3), returnFalse),
	returnTrue,
	Expression.Label(returnLabel)
)



x => x.Friends.All(x => x.Address.City.EqualsIgnoreCase("Cincinnati"))
...
x =>
{
	if (x == null) return false;
	var f = x.Friends;
	if (f == null) return false;
	var a = f.All(y =>
	{
		if (y == null) return false;
		var a2 = y.Address;
		if (a2 == null) return false;
		var c = a2.City;
		if (c == null) return false;
		if (c.EqualsIgnoreCase("Cincinnati") == false) return false;
		return true;
	});
	if (a == false) return false;
	return true;
}



x => x.Friends.FirstOrDefault(y => y.Gender == "Female").PhoneNumber
...
x =>
{
	if (x == null) return false;
	List<Person> f = x.Friends;
	if (f == null) return false;
	Func<Person, Boolean> l = y =>
	{
		if (y == null) return false;
		var g = y.Gender;
		if ((g == "Female") == false) return false;
		return true;
	};
	Person ff = f.FirstOrDefault(l);
	if (ff == null) return false;
	String p = ff.PhoneNumber;
	if (p == null) return false;
	return true;
}



x => x.Friends.FirstOrDefault(y => y.Gender == "Female" && y.PhoneNumber != null).PhoneNumber
...
x =>
{
	if (x == null) return false;
	List<Person> f = x.Friends;
	if (f == null) return false;
	Func<Person, Boolean> l = y =>
	{
		if (y == null) return false;
		var g = y.Gender;
		if ((g == "Female") == false) return false;
		return true;
	};
	Person ff = f.FirstOrDefault(l);
	if (ff == null) return false;
	String p = ff.PhoneNumber;
	if (p == null) return false;
	return true;
}



x => x.Friends.FirstOrDefault(y => y.LivesIn("Cincinnati"))
... should be the same as ...
x => x.Friends.Any(y => y.LivesIn("Cincinnati"))
... what to do about null references inside of methods/properties?
	... all exceptions get caught and returned
		NREs inside methods are just like any other exception
		methods should be Verified independently

... what about null arguments?
	... only null literals

... null return values of methods?
	... just like any other null

BuildRobustBlock : (Expr currentExpr) => (List<Expr> varExpr, List<Expr> blockExprs)

var errors = Verify.That(thing)
	.Is(x => ..., "Error message")
	.Is(x => ..., "Error message")
	.IsNot(x => ..., x => "Error message of" + x.Prop)
	.Branch(v => v
		.Is(x => ...)
		.Is(x => ...)
		.Is(x => ...))
	.Is(x => ...)

data V a = Good a | Bad
Func<Func<A, B>, V<A>, V<B>> map = f, Bad => Bad, f, (Good x) => V(f x)
Func<A, V<A>> notNull = x => x != null
```