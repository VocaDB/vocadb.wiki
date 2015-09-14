# Root entities
Root entities can generally be searched. They all use 32-bit integers as primary key. Root entity types are defined by the EntryType enumaration.

* Album
* Artist
* Discussion topic
* Release event
* Release event series
* Song
* Song list
* User
* Tag. 

Tags are an exception, they use tag name (string) as primary key, although there's also a generated 32-bit integer key with unique constraint.

# Child entities
Child entities belong to a root entity. Generally they cannot be searched individually. Child entities can have any primary key type, most of them are using either 64-bit or 32-bit integers (depending on the expected number of these entities)

* Tag usages (for artists, albums, songs)
* Comments
* Archived versions
* Names (for artists, albums, songs)