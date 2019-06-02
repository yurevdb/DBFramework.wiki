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
Every time the `Commit()` function is called, the context is using a `DBActionProvider` to interact with the database specified when creating the context. The `DBActionProvider` is the object used to interact with a database and implements things like CRUD actions etc.

You can create your own `DBActionProvider` by inheriting from the abstract class `DBActionProvider`. In the `OnContextCreating()` function in the context, you can then call the function `Use<TActionProvider>()` to use your own defined action provider.

The TestContext here is an example of a context inherited from the `DBContext` with everything needed to work. This includes at least 1 `DBSet<>` (corresponds to a table on the database) and the virtual function `OnContextCreating()` where you can specify the action provider to use. This is the point where you choose your database.
You also get access to the `DBContextBuilder` where you can set constraints for the different properties on the model for the `DBSet<>`. This is then stored in a Schema that is used by the action provider to access the database and make sure the data is correctly set and will warn the user if the data does not fit the constraints given.

```c#
class TestContext : DBContext
{

    /// <summary>
    /// The set of users
    /// </summary>
    public DBSet<User> Users { get; set; }

    /// <summary>
    /// Default Constructor
    /// </summary>
    public TestContext() : base(connString) { }

    public override void OnContextCreating(DBContextBuilder contextBuilder)
    {
        // Set the options
        Options.Use<SqlDBActionProvider>();

        // Call base function
        base.OnContextCreating(contextBuilder);

        // Set constraints
        contextBuilder.Model<User>().HasKey(m => m.Id);
        contextBuilder.Model<User>().IsRequired(m => m.IsEnabled);
        contextBuilder.Model<User>().IsRequired(m => m.CreatedDateUTC);
    }
}
```
