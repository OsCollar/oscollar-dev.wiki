## Authorizer prim and blocklist prims
We store various data in texture uuid and texture offsets. If the object is a prim, it MUST have *some* hollow AND pathcut to make all sides ("materials") writable with a texture. When using a mesh object instead, make sure the mesh has 8 materials.

If the collar has seperate prims for the core scripts (preferred), then the prim holding oc_auth can have any name. In the case where the root prim holds any and all scripts, an empty 'authlist' prim MUST be linked.

Any number of 'blocklist' prims can be linked or none at all. Each blocklist can hold 8 blocked people.

## Remote
After 7.0.3, The pet button prim name changed from 'pet' to 'menu pet'