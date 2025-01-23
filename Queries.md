
**See: [Category & Mask Bits](https://github.com/selimanac/defold-daabbcc/wiki/Category-and-Mask-Bits)**

### daabbcc3d.query_aabb(`group_id`, `position`, `width`, `height`, `depth`, `[mask_bits]`, `[get_manifold]`)

Query the possible overlaps using raw AABB. 

**Parameters**

* `group_id` (uint8) - Group ID
* `position` (vector3) - Position of AABB.
* `width` (uint32) -  Width of AABB.
* `height` (uint32) -  Height of AABB.
* `depth` (uint32) - Depth of AABB.
* `mask_bits` (uint64)[optional] - Default is **all**
* `get_manifold` (boolean)[optional] -  Get collision manifold. Default is **false**

**Returns**

* `result` (table) - Table of possible overlapping AABB IDs or manifold.
* `count` (uint32) - Count of `result` table.


**Example**

```lua

local group_id = aabb.new_group()

-- Example mask
local collision_bits = {
	PLAYER      = 1, 
	ENEMY       = 2, 
	ITEM        = 4,
	ALL         = bit.bnot(0)  -- -1 for all results
}
local mask_bits = bit.bor(collision_bits.ENEMY, collision_bits.ITEM) -- Example masks
local position = vmath.vector3(10)
local width = 50
local height = 50
local depth = 50

local result, count =  daabbcc3d.query_aabb(group_id, position, width, height, depth, mask_bits)

if result then
	for i = 1, count do
		print(result[i])
	end
end

```

---

### daabbcc3d.query_id(`group_id`, `aabb_id`, `[mask_bits]`, `[get_manifold]`)

Query the possible overlaps using AABB ID.

**Parameters**

* `group_id` (uint8) - Group ID
* `aabb_id` (int32) - AABB ID.
* `mask_bits` (uint64)[optional] - Default is **all**
* `get_manifold` (boolean)[optional] -  Get collision manifold. Default is **false**

**Returns**

* `result` (table) - Table of possible overlapping AABB IDs or manifold.
* `count` (uint32) - Count of `result` table.

**Example**

```lua

local group_id = aabb.new_group()

-- Example mask
local collision_bits = {
	PLAYER      = 1, 
	ENEMY       = 2, 
	ITEM        = 4,
	ALL         = bit.bnot(0)  -- -1 for all results
}
local mask_bits = bit.bor(collision_bits.ENEMY, collision_bits.ITEM) -- Example masks
local width = 50
local height = 50
local go_url = msg.url("/go")
local aabb_id = aabb.insert_gameobject(group_id, go_url, width, height)

local result, count =  daabbcc3d.query_id(group_id, aabb_id, mask_bits)

if result then
	for i = 1, count do
		print(result[i])
	end
end

```

---

### daabbcc3d.query_aabb_sort(`group_id`, `position`, `width`, `height`, `depth`, `[mask_bits]`, `[get_manifold]`)

Query possible overlaps using a raw AABB.
Returns a result table with AABB IDs and distances, ordered from closest to farthest.

**Parameters**

* `group_id` (uint8) - Group ID
* `position` (vector3) - Position of AABB.
* `width` (uint32) -  Width of AABB.
* `height` (uint32) -  Height of AABB.
* `depth` (uint32) - Depth of AABB.
* `mask_bits` (uint64)[optional] - Default is **all**
* `get_manifold` (boolean)[optional] -  Get collision manifold. Default is **false**

**Returns**

* `result` (table) - Table of possible overlapping AABBs or manifold. The `result` table contains aabb_ids and distances or manifold.
* `count` (uint32) - Count of `result` table.

**Example**

```lua

local result, count =  daabbcc3d.query_aabb_sort(group_id, position, width, height, depth)

if result then
	for i = 1, count do
		pprint(result[i])
	end
end

```
---

### daabbcc3d.query_id_sort(`group_id`, `aabb_id`, `[mask_bits]`, `[get_manifold]`)

Query the possible overlaps using AABB ID.
Returns a result table with IDs and distances, ordered from closest to farthest.

**Parameters**

* `group_id` (uint8) - Group ID
* `aabb_id` (int32) - AABB ID.
* `mask_bits` (uint64)[optional] - Default is **all**
* `get_manifold` (boolean)[optional] -  Get collision manifold. Default is **false**

**Returns**

* `result` (table) -  Table of possible overlapping AABBs or manifold. The `result` table contains aabb_ids and distances or manifold.
* `count` (uint32) - Count of `result` table.

**Example**

```lua

local result, count =  daabbcc3d.query_id_sort(group_id, aabb_id)

if result then
	for i = 1, count do
		pprint(result[i])
	end
end

```
---

