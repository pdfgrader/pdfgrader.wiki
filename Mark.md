# General Overview

Fairly straightforward object to represent the Mark. A Mark is the actual object to represent 

# Dependencies

- Xml
- Gee

# Functions 

There won't be any descriptions, since these are all fairly self explanatory. This should be used more of a reference. 

- Mark(int id, double worth, string desc, bool unique)
- get_id()
- get_worth()
- set_worth(double w)
- get_description()
- set_description(string d)
- get_hot_key()
- set_hot_key(uint hk)
- to_string() 
- save(Xml.TextWriter saver) throws FileError