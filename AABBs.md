
**See: [Category & Mask Bits](https://github.com/selimanac/defold-daabbcc3d/wiki/Category-and-Mask-Bits)**

For objects that are static or infrequently moving, it is recommended to use `daabbcc3d.insert_aabb()` instead of `daabbcc3d.insert_gameobject()` to avoid unnecessary calculations.

### daabbcc3d.insert_aabb(`group_id`,`position`,`width`,`height`,`depth`,`[category_bit]`)

Insert AABB into the group.

**Parameters**

* `group_id` (uint8) - Group ID
* `position` (vector3) - Position of AABB.
* `width` (float) -  Width of AABB.
* `height` (float) - Height of AABB.
* `depth` (float) - Depth of AABB.
* `category_bit` (uint64)[optional] - Single category bit which aabb belongs to. Default is **all**

**Returns**

* `aabb_id` (int32) - New aabb ID

**Example**

```lua

-- Example mask
local collision_bits = {
	PLAYER      = 1, 
	ENEMY       = 2, 
	ITEM        = 4
}

local width = 50
local height = 50
local depth = 50
local position  = go.get_position(".")
local group_id = aabb.new_group()

local aabb_id = daabbcc3d.insert_aabb(group_id, position, width, height, depth, collision_bits.PLAYER)

```

---

### daabbcc3d.insert_gameobject(`group_id`,`go_url`,`width`,`height`,`depth`,`[category_bit]`,`[get_world_position]`)

Insert Gameobject and the associated AABB into a group.
Most suitable for constantly moving gameobjects. If your gameobject is static then use `daabbcc3d.insert_aabb()` instead.  

When using `daabbcc.insert_gameobject()`, you **must** call `daabbcc.remove()` before the game object is deleted, either before `go.delete()` or inside the game object script's `final()` function. Failing to do so leaves a stale reference in the update loop, which can cause a crash on the next frame. Alternatively, you may set the `validate_gameobjects` setting to `true` during initialization.

**Parameters**

* `group_id` (uint8) - Group ID
* `go_url` (msg.URL) - URL of Gameobject.
* `width` (float) -  Width of AABB.
* `height` (float) -  Height of AABB.
* `depth` (float) - Depth of AABB.
* `category_bit` (uint64)[optional] - Single category bit which aabb belongs to. Default is **all**
* `get_world_position` (bool)[optional] - Get world position of gameobject. Default is **false**

**Returns**

* `aabb_id` (int32) - New aabb ID

**Example**

```lua

-- Example mask
local collision_bits = {
	PLAYER      = 1, 
	ENEMY       = 2, 
	ITEM        = 4,
}
local go_url = msg.url("/go")
local width = 50
local height = 50
local depth = 50
local group_id = aabb.new_group()

local aabb_id = daabbcc3d.insert_gameobject(group_id, go_url, width, height, depth, collision_bits.ENEMY, false)

```

---

### daabbcc3d.update_aabb(`group_id`,`aabb_id`,`position`, `width`,`height` ,`depth`)

Updates the AABB position and size when you change its position or/and size.
Gameobject AABB positions will be overwritten by internal update when it is set.

**Parameters**

* `group_id` (uint8) - Group ID
* `aabb_id` (int32) - AABB ID.
* `position` (vector3) - Position of AABB.
* `width` (float) -  Width of AABB.
* `height` (float) -  Height of AABB.
* `depth` (float) - Depth of AABB.

**Example**

```lua

local width = 50
local height = 50
local depth = 50
local position = vmath.vector3()
local group_id = aabb.new_group()
local aabb_id = aabb.insert_aabb(group_id, position, width, height, depth)

local position = vmath.vector3(5)
local new_width = 60
local new_height = 60
local new_depth = 60
daabbcc3d.update(group_id, aabb_id, new_position, new_width, new_height, new_depth)

```

---

### daabbcc3d.update_gameobject_size(`group_id`, `aabb_id`, `width`, `height` ,`depth)

Updates the AABB size related to the Gameobject.

**Parameters**

* `group_id` (uint8) - Group ID
* `aabb_id` (int32) - AABB ID.
* `width` (float) -  Width of AABB.
* `height` (float) - Height of AABB.
* `depth` (float) - Depth of AABB.

**Example**

```lua

local go_url = msg.url("/go")
local width = 50
local height = 50
local depth = 50
local group_id = aabb.new_group()
local aabb_id = aabb.insert_gameobject(group_id, go_url, width, height, depth)
	
local new_width = 60
local new_height = 60
local new_depth = 60
daabbcc3d.update_gameobject_size(group_id, aabb_id, new_width, new_height, new_depth)

```

---

### daabbcc3d.remove(`group_id`, `aabb_id`)

Removes the AABB and Gameobject from group.

When using `daabbcc.insert_gameobject()`, you **must** call `daabbcc.remove()` before the game object is deleted, either before `go.delete()` or inside the game object script's `final()` function. Failing to do so leaves a stale reference in the update loop, which can cause a crash on the next frame. Alternatively, you may set the `validate_gameobjects` setting to `true` during initialization.

**Parameters**

* `group_id` (uint8) - Group ID
* `aabb_id` (int32) - AABB ID.

**Example**

```lua

local go_url = msg.url("/go")
local width = 50
local height = 50
local group_id = aabb.new_group()
local aabb_id = aabb.insert_gameobject(group_id, go_url, width, height)

daabbcc3d.remove(group_id, aabb_id)

```

---

