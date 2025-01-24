
**See: [Category & Mask Bits](https://github.com/selimanac/defold-daabbcc3d/wiki/Category-and-Mask-Bits)**

### daabbcc3d.raycast(`group_id`, `start_position`, `end_position`, `[mask_bits]`, `[get_manifold]`)

Perform ray casts against the group.

**Parameters**

* `group_id` (uint8) - Group ID
* `start_position` (vector3) - Ray start position.
* `end_position` (vector3) - Ray end position.
* `mask_bits` (uint64)[optional] - Default is **all**
* `get_manifold` (boolean)[optional] -  Get collision manifold. Default is **false**

**Returns**

* `result` (table) - Table of possible overlapping AABB IDs or manifold.
* `count` (uint32) - Count of `result` table.

**Example**

```lua

local group_id = aabb.new_group()

local collision_bits = {
	PLAYER      = 1, 
	ENEMY       = 2, 
	ITEM        = 4,
	ALL         = bit.bnot(0)  -- -1 for all results
}

local mask_bits = bit.bor(collision_bits.ENEMY, collision_bits.ITEM)
local ray_start = vmath.vector3(0, 0, 0)
local ray_end = vmath.vector3(365, 370, 0)

local result, count =  daabbcc3d.raycast(group_id, ray_start, ray_end, mask_bits)

if result then
	for i = 1, count do
		 print(result[i])
	end
end

```

---


### daabbcc3d.raycast_sort(`group_id`, `start_position`, `end_position`, `[mask_bits]`, `[get_manifold]`)

Perform ray casts against the group.
Returns a result table with AABB IDs and distances, ordered from closest to farthest.

**Parameters**

* `group_id` (uint8) - Group ID
* `start_position` (vector3) - Ray start position.
* `end_position` (vector3) - Ray end position.
* `mask_bits` (uint64)[optional] - Default is **all**
* `get_manifold` (boolean)[optional] -  Get collision manifold. Default is **false**


**Returns**

* `result` (table) - Table of possible overlapping AABBs. The `result` table contains aabb_ids and distances.
* `count` (uint32) - Count of `result` table or manifold.

**Example**

```lua

local group_id = aabb.new_group()

local ray_start = vmath.vector3(0, 0, 0)
local ray_end = vmath.vector3(365, 370, 0)

local result, count =  daabbcc3d.raycast_sort(group_id, ray_start, ray_end)

if result then
	for i = 1, count do
		 print(result[i])
	end
end


```

---

