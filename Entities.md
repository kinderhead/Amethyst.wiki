## Creating an `Entity`

`Entity` is basically a wrapper around a `ScoreRef`. Each `Entity` contains a unique `ID` variable.

Creating an `Entity`:
```csharp
var entity = EntityRef(/*Target*/);
```

If the entity does not already have an `ID`, then it is given one. If it already has an `ID`, then it won't replace it. `EntityRef()` and other similar methods have overloads that take a `ScoreRef` instead of creating a new with `Local()`.

More examples:
```csharp
// Gets @s
var entity1 = EntityRef(TargetSelector.Self);

// Will throw an error because EntityRef only accepts one target
var entity2 = EntityRef(new TargetSelector(TargetType.e));
```

## Entites and Global Variables

`Entity`, just like all other variable types if they allow globals (`Global()`), can be declared like:
```csharp
Entity Player;

protected override void Main()
{
    Player = GlobalEntityRef(new TargetSelector(TargetType.p)); // Or EntityRef(new TargetSelector(TargetType.p), Global());
}
```

Be careful to keep the order of global variable declarations to prevent variables from swapping with each other. The `Global(string)` overload can be used to prevent this.

## Execute As `Entity`

Executing as an `Entity`:
```csharp
entity.As(() =>
{
    AddCommand(new SayCommand("It's a me"));
});
```

By default, `Entity.As()` will also do `execute at`. This can be changed by passing `false` to `Entity.As()`. For optimization purposes, repeated calls to the same `Entity.As()` will be ignored. If the current executing target is changed without `Entity.As()`, then `Entity.As()` would need the `force` parameter set to `true`.

## Summoning

Entites can be summoned using `Summon()`

Example:
```csharp
var entity = Summon(Entities.Cow);
```

Initial NBT data support has not been added yet.

Similarly to `AllocIfNull<T>()`, there is a `SummonIfDead()`.

Example:
```csharp
Entity Thing;

protected override void Main()
{
    Thing = SummonIfDead(Global(), Entities.Zombie, new(0, 100, 0));
}
```

## `EntityWrapper`s

Some special entites have wrapper classes for easier manipulation. More will be added in the future. They can be created using the generic versions of `EntityRef<T>()`, `Summon<T>()`, and more.

* `Interaction`
