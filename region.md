A region is a group of functions, scripts, variables, constants, and other code. Regions are similar to namespaces, found in other programming languages.

```
script 1 open {
   stuff::v = stuff::c;
   stuff::f();
}

region stuff {
   int v = 0;
   enum c = 123;
   void f() {}
}
```

A region is created by using the <code>region</code> keyword, followed by the name and body of the region. The body is delimited by braces and contains code like functions, scripts, and variables. In the above example, we have a region called <code>stuff</code>. It contains a variable, a constant, and a function.

To use an item of a region, we specify the region name, followed by the item we want to use. In script 1, we first select the constant from the region, then assign it to the variable found in the same region. Finally, we call the function.

---

You can have as many regions as you want.

Items of one region don't conflict with the items of another region. This means you can have a function called <code>f()</code> in one region and a function called <code>f()</code> in another region. They are different functions with the same name, but can exist because they are in different regions.

```
script 1 open {
   stuff::f();
   other_stuff::f();
}

region stuff {
   void f() {}
}

region other_stuff {
   void f() {}
}
```

---

A region can contain other regions. The region that contains the other region is called the parent region, and the region being contained is called the child region, or a nested region.

```
script 1 open {
   parent::f();
   parent::child::f();
}

region parent {
   void f() {}
   region child {
      void f() {}
   }
}
```

We access the item of a child region like any other item. In the above example, from the <code>parent</code> region we select the <code>child</code>, then from the <code>child</code> region we select the <code>f()</code> function.

---

Code found outside a region you create is part of the __upmost__ region. The upmost region is an implicitly-created region that contains all other regions, and other code.

```
// HERE: In upmost region.

region a {
   // HERE: In region `a`
}

region b {
   // HERE: In region `b`
}

// HERE: In upmost region.
```

The upmost region doesn't have a name. You can refer to the upmost region using the `upmost` keyword.

```
int a = 123;

script 1 open {
   int a = 321;
   Print( i: a );         // Output: 321
   Print( i: upmost::a ); // Output: 123
}
```

In the above example, the inner `a` variable hides the outer `a` variable. To access the outer variable, we first select the upmost region, then from the upmost region, we select the variable.

---

Inside a region, only the items of the region are visible. To use an item found outside the region, there are multiple ways.

```
region a {
   void f() {}
}

region b {
   script 1 open {
      upmost::a::f();
   }
}
```

In the above example, we access `f()` by first going into the upmost region, then into the `a` region where we find the function. Accessing items through the upmost region can get cumbersome. Instead, we can import items from a region.

---

```
region b {
   import upmost: a;
   script 1 open {
      a::f();
   }
}
```

When making an `import`, we first select what region we want to import from. Then we select which items we want to import. In the above example, we select the upmost region, and from the upmost region, we select the `a` region to be imported.

---

```
region b {
   import upmost: a_alias = a;
   script 1 open {
      a_alias::f();
   }
}
```

We can create an alias to an imported item.

---

```
region b {
   import upmost: top = region;
   script 1 open {
      top::a::f();  
   }
}
```

We can also create an alias to the selected region. In the above example, we select the upmost region, then use the `region` keyword to refer to the selected region as the item to import. At the same time, we create an alias to it.

---

```
region b {
   import upmost: region = a;
   script 1 open {
      f();
   }
}
```

We can establish a relationship with another region. This is like importing every item from a region. The item selected during the `import` must be a region for this to work.

---

You can import multiple items by separating them with a comma.

```
region a {
   import std: Print, Delay;
   script 1 open {
      Delay( 35 * 3 );
      Print( s: "Hello, World!" );
   }
}
```

_Sidenote:_ The standard functions `Print()` and `Delay()` are found in the `std` region. The `std` region is found in the upmost region. The `std.acs` file creates the `std` region.

Note how we don't need to specify the upmost region in the `import`; using just `std` is enough. It is assumed that the first region specified is found in the upmost region.
