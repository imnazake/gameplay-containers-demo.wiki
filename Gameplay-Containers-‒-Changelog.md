# Plugin - Changelog

## Version 1.1

### Fixes
- Resolved a crash occurring during the looting of dropped world items.

### Enhancements
- Introduces a new function to enforce replication of world item content from the server to relevant clients.
- Adds a new function enabling partial looting of world items.
- Exposes additional gameplay container functions to blueprints.
- Implements gameplay tags for fragments, facilitating retrieval via the IGameplayTagAssetInterface.
- Introduces a new function to the item definition for retrieving gameplay tags owned by all fragments or a specific fragment.
- Incorporates rarity fragments for gameplay items, featuring custom layout widgets for slot and tooltip representations.
- Enhances item sorting capabilities within gameplay containers. Initially supports sorting by name, extendable to any item property.
- Introduces functions for transferring items between gameplay containers, including partial transfers.
- Implements a new random loot generation fragment and the ability to generate loot based on probability percentages and specified item tables.
- Introduces a class for random loot generation settings, customizable per container, along with functions for probability-based item selection.
- Adds ability tasks for item transfer, sorting, and looting operations.
- Introduces new ability costs for applying costs using gameplay container items and item stats for different containers.
- Includes new base classes for abilities originating from items and equipment.

## Version 1.0
- Initial Release
