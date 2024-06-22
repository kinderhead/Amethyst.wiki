# `RuntimeObject<T>`

`RuntimeObject<T>`s allow for structured access to NBT compounds in storage.

There are a few builtin objects:
* `MCList<T>`
* `RuntimePointer<T>` (doesn't behave exactly like other objects)
* And more to come

Defining custom `RuntimeObject<T>`s with the source generator (as seen in the `TNTCannon` project):
```csharp
[RuntimeObject("funny")]
public partial class Funny(IPointer<Funny> prop) : RuntimeObject<TNTProject, Funny>(prop)
{
    internal sealed class Props
    {
        [RuntimeProperty("prop")]
        public NBTInt Prop { get; set; }

        [RuntimeProperty("str")]
        public NBTString Str { get; set; }

        [RuntimeProperty("other")]
        public Funny Other { get; set; }
    }

    // These get placed into folder in your namespace which corresponds to the name of the object
    // Example: this will be saved as tnt:funny/say
    // Datapack.Net will catch duplicate functions and throw an error
    [DeclareMC("say")]
    private static void _Say(Funny self)
    {
        State.Print(self.Prop);
    }

    // Optional constructor:
    // [DeclareMC("init")]
    // private static void _Init(MCList<T> self)
    // {
    //
    // }
}
```

The internal `Props` class contains all the properties that the object has. The source generator automatically creates the wrapper around the pointer magic to provide a (hopefully) seamless experience.