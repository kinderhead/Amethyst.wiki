There is experimental reference counting that is not guaranteed to work at any given moment for now. This allows for an "alloc and forget" mentality. This article is about manual memory management.

## `Alloc<T>`

`Alloc<T>` allocates an `NBTType` to the heap. If `free` is `true` and the `ScoreRef` location (defaults to a local variable) is local, then the pointer will be freed upon going out of scope.

Example:
```csharp
// Will be automatically freed
var a = Alloc<NBTString>("Hello");

// Will not be freed automatically
var b = Alloc<NBTDouble>(3.14, false);
b.Free();

// Will not be freed automatically
// Be sure this only runs once, preferably in main
var c = AllocIfNull<NBTLong>(Global(), -1);
```

### Global Variables and Reload Persistence

If allocating using a global variable using `Alloc<T>`, then it will be re-allocated on every reload. CubeLib will give a warning if you try to do this (the `AllocObj<T>` version currently does not do this). `AllocIfNull<T>` should be used instead which only allocates the object if it hasn't before.

## `AllocObj<T>`

Works similarly to `Alloc<T>`, but instead creates runtime objects and calls their constructors. They don't have a `free` argument, but instead have a `cleanup` one. By default, `AllocObj<T>` will also create a `RuntimePointer<T>` to optimize method calls by default, and if `cleanup` is true then this pointer will be removed.

Example:
```csharp
var obj = AllocObj<MyObject>();

// Still need to do this
obj.FreeObj(); // Or obj.Pointer.Free();
```