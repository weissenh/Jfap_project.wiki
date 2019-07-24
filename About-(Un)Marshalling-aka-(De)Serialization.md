# General notes
- see also the slides about the factory pattern (double dispatch)
- read and write methods should be kept as 'parallel' as possible:
 if you write in a different style than you read, you won't get the same object when you write it and then read it back in
- why so complicated? 
  - one of the reasons is that we want to separate what is stored from how it is stored: 
   in each Storable class we only define what should be stored (usually all instance variables), but leave it to the MarshallingContext how exactly it is written to a file. 
  At the same time, the MarshallingContext only provides read/write methods 
  for some primitive data types (ints, Strings, ...) as well as Storable and Collections of Storables.
  This class doesn't know anything about Characters vs Tiles vs Wearables and it doesn't need to.

## Classes involved
- MarshallingContext is an *interface*, JSONMarshallingContext is an *implementation* of that interface (we _could_ add other implementations like XMLMarshallingContext for instance)
- Storable is an *interface*, Tile, Character and other classes *implement* its methods (namely marshall and unmarshall)

## How it is done
- Marshall
  - aka write/save/serialize
  - first we check if we've already written this object, if yes, we don't write the whole object again, but just its id,
  if we haven't seen it so far, we have to write the complete object and store it in the cache (for the second time we encounter it).
- Unmarshall
  - aka read/load/deserialize
  - parallel to the other direction, we first check whether we have 'seen' this object before: if we have, we just ask the readcache for it. Otherwise we have to read in the complete json object and add it to the cache

## Some _'ah.. that's why'_ moments
- stack contains JSONObjects we're not finished with (reading from them or writing to them)
- unlike the write cache (mapping objects to string ids), the read cache (mapping string ids to objects) shouldn't be an _Identity_HashMap
- don't forget to check whether you are currently working with a null pointer
- if you would like to pop from the stack, first check if the stack is empty (if it shouldn't be empty no matter what input, you can use an assert statement for this)
- whenever you pop from the stack, make sure that there is a corresponing push to the stack somewhere (or vice versa):
- if the loading/saving didn't work, check whether you've forgotten to write/read some instance variable in the marshall/unmarshall methods (especially when variables were added only recently)
- readAll won't work if List/Collection it should write to is null: prevent this by always initializing such objects (either in the constructor or together with their declaration).
- first add to cache, then do the recursion (to read/write an object you have to read/write its immediate sub-objects which again can have other objects inside them ...), because inside an object there can be something pointing back to read (Tile contains Room it is in, Room contains Tiles...)


See also [Wikipedia Marshalling](https://en.wikipedia.org/wiki/Marshalling_(computer_science)) and [Wikipedia Serialization](https://en.wikipedia.org/wiki/Serialization)