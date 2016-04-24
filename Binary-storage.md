* Idea
Internal storage is based on Haskell Strings and Lists.  This costs much more CPU power and memory as it should.  While it's simpler to work with the current approach, it shouldn't be removed yet.  Storage should get an additional contructor which allows to store binary data.  The Storageable instance can decide how to store the data.

data Storage = Storage String String MetaList
             | BinStorage String String BinData

To make it simpler, Esge should provide an API to create, store and access this data.

* Usage

