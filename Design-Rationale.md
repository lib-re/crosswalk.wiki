## _Implementing_ Accessors over _Extending_ a Generic Class ##

It's important, in keeping with the philosophy of the [Dublin Core](), to separate 
  [syntax and semantics](), in order to:
- avoid the creation of a sort of peta-standard (meta-metadata standard),
- optimize for flexibility in data storage 
- ease the process of adding new standards to the software
- allow for incomplete fulfillment of a given singular schema.

These benefits are made possible through adherence to the principle of **single responsibility**
  or the "**separation of concerns**." 

In this instance, accessors afford a conceptual differentiation between the _standard itself_ 
  (the data format) and the standard's potential interoperability with others (the accessor methods). 

### Interpretation as Data is Implementing a Pseudo-schema ###

It's important to avoid the potential pitfall of creating a sort of peta-standard while 
  interpreting the data into the schema of the running program you create. A shared and
  extendable object-type is cleaner for those scenarios which afford a rigid and 
  compliant, limited set of standards, but it ultimately tends toward _becoming_ an 
  un-clarified standard unto itself as the list and differences grow.

### Flexibility and Extensibility
Implementing an accessor-style interface reduces the amount of overhead involved with 
  adding a new "column" to the crosswalk considerably, since it allows flexibility in the 
  particular implementation of how the _data_ side of the equation. 

Users wanting to add support for their schema into lib-re/crosswalk, therefore, have ultimate
  freedom in regards to the manner in which they implement the data side, drastically 
  decreasing the difficulty, potential loss, and complexity of maneuvering the metadata into 
  an alternate format.

### Incompleteness ###

There are some translations that cannot or even _should not_ take place. If the goal is to provide a 
  transition between library, archive, museum, and gallery metadata, and generally as the number of 
  supported schemas increases, there's bound to be a point at which it is improper to return an 
  actual value for a given query. 

Given the _implementation_/interface method, it is possible to throw an exception at such times (e.g. an 
  "IncompatibleTranslationException" when asking for information such as a narrative description from a 
  MARC record. 