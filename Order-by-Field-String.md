# Order by Field String

## Description

The `Order By` extension lets you sort by field name and even use [sql-like syntax](#order-by-sql-like-syntax).

``` cs
context.Set<Comment>().OrderBy("PostId asc, User.UserId Desc, Index")
```

## Features

The library provides `OrderBy`, `OrderByDescending`, `ThenBy`, `ThenByDescending` similar to the native function.

And `OrderThenBy`, `OrderThenByDescending` can automatically determine the use order or then order.

Finally, `OrderBy` can do sql-like sorting.

### Order by field name

``` cs
context.Set<Comment>().OrderByDescending("PostId")
```

``` sql
... ORDER BY "c"."PostId" DESC
```

### Order by foreign key field name

``` cs
context.Set<Comment>().OrderBy("User.Name")
```

``` sql
...
INNER JOIN "Users" AS "u" ON "c"."UserId" = "u"."UserId"
ORDER BY "u"."Name"
```

### Then by

``` cs
context.Set<Comment>().OrderBy("PostId").ThenBy("User.Name")
```

``` sql
... ORDER BY "c"."PostId", "u"."Name"
```

### Order then by

``` cs
context.Set<Comment>().OrderThenBy("PostId").OrderThenByDescending("User.UserId")
```

``` sql
... ORDER BY "c"."PostId", "u"."UserId" DESC
```

### Order by anonymous type

Anonymous types can omit the name, the function will search for a matching name for each property in order.

``` cs
var query = from user in context.Set<User>()
            join comment in context.Set<Comment>()
                on user.UserId equals comment.UserId
            select new { user, comment };

query.OrderBy("comment.PostId")
// Same result as above
query.OrderBy("PostId")
```

``` sql
... ORDER BY "c"."PostId"
```

### Order by sql-like syntax

This feature is only for `OrderBy`.

Syntax: column_name1 ASC|DESC, column_name2 ASC|DESC...

ASC/DESC is ignore case, ASC can be omitted.

``` cs
context.Set<Comment>().OrderBy("PostId asc, User.UserId Desc, Index")
```

``` sql
... ORDER BY "c"."PostId", "u"."UserId" DESC, "c"."Index"
```
