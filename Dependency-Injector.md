This will go over the basics on how to use the dependency injector

### The common use of dependency injectors

It is important to understand the following problem in order to understand how the dependency injector works if you haven't worked with dependency injectors before.

Consider the following code

> Program.cs

```cs
class Program
{
    static void Main(string[] args)
    {
        A o1 = new A();
        B o2 = new B();
    }
}
```

> A.cs

```cs
public class A // A will be used as a singleton class
{
    // Do stuff
}
```

> B.cs

```cs
public class B // Now we need A's singleton instance, without assigning it manually or in a constructor
{
    A aInstance;

    // Assigning aInstance is not possible from the outside of class B, and assigning aInstance from the constructor EVERYTIME feels annoying, so how?
}
```

This is where dependency injection comes to save the day

### Registering a class

First of all, we have to register an instance of any class to the dependency injector.  
We'll stick to our small project example, so you can understand better how it works.

> A.cs

```cs
using Elementary;

public class A
{
    public A()
    {
        DependencyInjector.Register(this); // Now we have added this instance of class A to the dependency injector's list of dependencies
    }
    // Do stuff
}
```

### Injecting and retrieving

Still sticking to our small example project, we now need to retrieve the instance of class A we added to the dependency injector's list of dependencies. Here's how

> B.cs

```cs
public class B
{
    A aInstance;

    void OnInject(A a)
    {
        aInstance = a;
    }
}
```

> Program.cs

```cs
class Program
{
    static void Main(string[] args)
    {
        A o1 = new A();
        B o2 = new B();
        o2.Inject();
    }
}
```

And there goes! Now we have succesfully retrived the wanted instance of A from the list of dependencies, by implementing a `OnInject()` void method, and putting the wanted type instances into our parameters, if we created a class `C` and also added it to the dependency injector, adding an extra `C c` parameter to the `OnInject()` void method of `B`, would've also granted access to the class instance of `C`

### Extra magic tricks

You can also inject A directly into B in the constructor of B like so

> B.cs

```cs
public class B
{
    A aInstance;

    public B()
    {
        this.Inject();
    }

    void OnInject(A a)
    {
        aInstance = a;
    }
}
```

> Program.cs

```cs
class Program
{
    static void Main(string[] args)
    {
        A o1 = new A();
        B o2 = new B();
    }
}
```

And now from the moment `o2` is created, it'll have `o1` in his `aInstance` field immediately.