There are two types of variables: ones that can be represented as a score, and ones that are allocated into a heap in storage.

## `ScoreRef` (`IRuntimeArgument`)

`ScoreRef`s contain a target entity and a score. They can be used in arithmetic, conditionals, and more. They are the fastest and most efficient type of variable.

They can come in a few varieties:
* `MCBool`: Simple boolean for conditionals. 1 is true and 0 is false
* `HeapPointer<T>`: A basic pointer which just stores the key of an NBT compound in storage
* `Entity`: A wrapper around a single unique entity ID number
* And probably some more

They can be passed around, returned from functions, and more.

## `RuntimePointer<T>` and Pointers

Pointers are stored in the heap located at `cubelib:global heap`. The heap is an NBT compound where the keys are positive integers. `HeapPointer<T>`s are top level pointers which can only dynamically reference the top level heap storage. `RuntimePointer<T>`s are pointers which are allocated onto the heap just like other objects, but they also contain the key to any location in the heap. `RuntimePointer<T>`s allow for nesting pointers/object references. All `RuntimeObject`s are allocated directly into the heap, and objects that contain references to them store a `RuntimePointer<T>` instead.

Example: imagine an object called `Node` which contains a property `Other` of type `Node`. Instead of nesting `Node` objects, a `RuntimePointer<Node>` is located there instead.
```
C#: node.Other.Other.Other.Other.Other...
Minecraft: dereference(dereference(node.other).other)...
```

Runtime pointers are also created when an `MCList<T>` is indexed using a `ScoreRef`, and are automatically freed once the object goes out of scope. The object it's pointing to is not freed.