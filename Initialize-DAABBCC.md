All arrays are now pre-allocated, similar to how Defold handles them. Arrays will no longer grow dynamically, so it is your responsibility to set them up upfront. Initialization should only be done once.

### Default allocations for arrays(results) and hashtable(groups):

```lua
max_group_count = 3
max_gameobject_count = 128
max_query_result_count = 32
```

---

## Initialize using `game.project` file

Open your `game.project` file using a text editor, copy and paste the settings below, and adjust them as needed.

```lua
[daabbcc]
max_group_count = 3
max_gameobject_count = 128
max_query_result_count = 32
```

**Parameters**

* `max_group_count` (uint8) - Maximum number of Groups. Default is 3.
* `max_gameobject_count` (uint16) - The maximum number of gameobjects that can be added using [`daabbcc3d.insert_gameobject()`](https://github.com/selimanac/defold-daabbcc3d/wiki/AABBs#daabbccinsert_gameobjectgroup_idgo_urlwidthheightcategory_bit). Default is 128.
* `max_query_count` (uint16) - Maximum number of [Query](https://github.com/selimanac/defold-daabbcc3d/wiki/Queries) result for **a single** AABB. Default is 32.
