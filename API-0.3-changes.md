# Version 0.3 updates - type changes
## Add meta information to Invidual and Room
In v0.2, all metas of a storage which are not covered by the Storageable like Inidvidual und Room, will be lost when its transformed.  These types should now store and them and apply them again when it is transformed back to Storageable.

Then a Storage can be transformed into multiple Storageables.  This makes it possible to add features like health or mana for magic.

Mana and health will be removed from Inidvidual now.

## Action to Monad, Ingame read only
From outside, the it will not be possible to insert, or delete storages, or to add replies.  Instead, the Ingame can be manipulated inside an Action, which will become a monadic type.  For the monadic type, it will be possible to manipulate Ingame.  The same priciple of the IO monad.
