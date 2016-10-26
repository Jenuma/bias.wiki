I don't feel like making a kanban board for this yet, so I'm making another to do list.

* Make crossed out text more distinguishable, possible red coloring
* Add counter to show how many items remain uncrossed, possibly progress bar with "x of y items left"
* Add loading icons to activities to let the user know action is being taken
* Look into using fragments instead of new activities for everything
* Look into using worker threads for database queries instead of the main thread
* Add support for quantities and/or units
* Add mapping ability
* Add support for multiple lists (how? users can have many lists? authenticate to access a list? etc.)
* Add ability to edit items (might not be super important, will contemplate)
* Add unit tests

## Play Store Adaptation
1. Biggest problem: everybody's store is different.
    * Could make several maps to cover as much area as possible, and apologize for not having them all
    * Could ask community to make maps and submit them to me for review, adding them if okay
    * Could make tools to allow users to make their own maps (potentially too much data, and would alienate)
2. Freemium model with $.99 version and ad-enabled free version
3. Database management - lists would need to eventually expire, or have max size
    * Could potentially increase allowed item size for another $.99