Blossom's commands are centered around its config. If you wish to purely edit the config via JSON, then only the first command will be useful to you. Otherwise, the rest allow for in-game configuration!

***

**Config**

* `/blossom config reload`

  * Reloads the config.

* `/blossom config reset`

  * Resets the config to its default values.

***

**Query**

* `/blossom query exposed`

  * Queries if leaves must be exposed to a non-solid block for bees to attempt to grow.

* `/blossom query rate`

  * Queries the tick rate of bee attempts to grow leaves to flowering leaves.

* `/blossom query count`

  * Queries the min-max count range of apples dropped upon shearing.

***

**Set**

* `/blossom query exposed <value>`

  * Sets if leaves must be exposed non-solid block for bees to attempt to grow.

    * **value** : A boolean value.

* `/blossom set rate <value>`

  * Sets the tick rate of bee attempts to grow leaves to flowering leaves.

    * **value** : An integer value of the distance the HUD is raised.

* `/blossom set count <min> <max>`

  * Sets the min-max count range of apples dropped upon shearing.

    * **min** : An integer value of the minimum count of the itemstack.

    * **max** : An integer value of the maximum count of the itemstack.