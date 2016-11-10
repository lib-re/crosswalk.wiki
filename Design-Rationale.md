## _Implementing_ Accessors over _Extending_ a Generic Class ##

It's important, in keeping with the philosophy of the [Dublin Core](), to separate 
  [syntax and semantics](), in order to:
- avoid the creation of a sort of peta-standard,
- optimize for flexibility in data storage 
- ease the process of adding new standards to the software
- allow for incomplete 

### Interpretation as Data is Implementing a Pseudoschema ###

It's important to avoid the potential pitfall, evidenced in 
- [Issues in Crosswalking Content Metadata Standards]()
- [A Repository of Metadata Crosswalks]()

... of creating a sort of peta-standard while interpreting the data into the schema
  of the running program you create. A shared and extendable object-type is cleaner for 
  those scenarios which afford a rigid and compliant, limited set of standards, but 
  it ultimately tends toward _becoming_ an un-clarified standard unto itself as the 
  list and differences grow.  

### Flexibility and Interoperability ###

The interpretation of 

### Extensibility ### 

Implementing an accessor-style interface reduces the amount of overhead involved with 
  adding a new "column" to the crosswalk considerably, since it allows flexibility in the 
  particular implementation of how the _data_ side of the equation. 

Users wanting to add support for their schema into lib-re/crosswalk, therefore, have ultimate
  freedom in regards to the manner 

### Separation of Concerns ###

Accessors afford a conceptual difference between the _standard itself_ and the standard's 
  potential interoperability with others. 

### Incompleteness ###

There are some translations that cannot or even _should not_ take place. If you're shooting
  for an overall ...

It is possible to throw a "Incompatible Translation Exception" when asking for information such as 
  the narrative description from a MARC record. 