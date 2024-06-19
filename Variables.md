There are two types of variables: ones that can be represented as a score, and ones that are allocated into a heap in storage.

## `ScoreRef` (`IRuntimeArgument`)

`ScoreRef`s contain a target entity and a score. They can be used in arithmetic, conditionals, and more. They are the fastest and most efficient type of variable.

They can come in a few varieties:
* `MCBool`: Simple boolean for conditionals. 1 is true and 0 is false
* `HeapPointer<T>`: A basic pointer which just stores the key of an NBT compound in storage
* `Entity`: A wrapper around a single unique entity ID number
* And probably some more

They can be passed around, returned from functions, and more.

## `RuntimePointer<T>`

WIP