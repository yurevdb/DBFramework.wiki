# Usage
On this page will be explained how DBFramework should be used. 
While the framework is in development, this will be a mix between how it currently functions and how it will function in the future. But the master branch will always be accurate for the workflow described on this page.
## Introduction
The basic workflow with DBF is very similar (if not exactly the same) as Entity Framework.
```c#
using(var context = new TestContext())
{
    // Use the context here
}
```
In the example above, the `TestContext` was derived from the `DBContext` object. The `DBContext` object is the main connection between the code and the database. 
To access the database in code you would created `DBSet<TModel>` that correspond to the tables on your database. If the `DBSet<TModel>` was created with the context, they will automatically be set with the correct items from the database. 

To modify the database data you just modify the data in code with the `DBSet<TModel>` and then once you are ready to commit the data, call the `Commit()` function on the `DBContext`
## Basic Workflow Example
```c#
using (var context = new TestContext())
{
    var id = Guid.NewGuid();

    context.Users.Add(new User
    {
        Id = id,
        FirstName = "Yuré",
        LastName = "Vanderbruggen",
        IsEnabled = true,
        CreatedDateUTC = DateTimeOffset.UtcNow
    });

    await context.Commit();

    var u1 = from user in context.Users
            where user.Id == id
            select user;

    u1.FirstOrDefault().UserName = "Yurevdb";

    await context.Commit();

    var u2 = from user in context.Users
            where user.Id == id
            select user;

    context.Users.Remove(u2.FirstOrDefault());

    await context.Commit();
}
```
