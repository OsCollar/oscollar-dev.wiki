See also [Working on the device](https://github.com/lickx/oscollar-dev/wiki/Working-on-the-device)

## Authorizer prim and blocklist prims
We store various data in texture uuid and texture offsets. If the object is a prim, it MUST have *some* hollow AND pathcut to make all sides ("materials") writable with a texture. When using a mesh object instead, make sure the mesh has 8 materials.

If the collar has seperate prims for the core scripts (preferred), then the prim holding oc_auth can have any name. In the case where the root prim holds any and all scripts, an empty 'authlist' prim MUST be linked.

Any number of 'blocklist' prims can be linked or none at all. Each blocklist can hold 8 blocked people.

The core prims should have 'hidden' in the description unless they are LEDs. This is to cater for a edge case where a collar is made unhidden AND script loss occured (then the unhide function knows to keep those prims hidden).

## Remote
After 7.0.3, The pet button prim name changed from 'pet' to 'menu pet'

## AO
A new invisible button has been added called 'settings'. To recover from state-loss.

## Meshlabel
These used to be hardcoded to 6 characters (6 materials) but now can be any size up to 8 per mesh. When combining multiple labels, all labels need to contain the same amount of characters. So 2x8 is fine, but 1x8 and 1x4 will cause issues.

## Locks
For simple designs, just use Lock as prim name. For fancier designs use both OpenLock and ClosedLock:  
*Note these are in the name not description*  
- Lock - If there is just 1 lock design, use this in the lock prim names  
- OpenLock - These prims will only be shown when the device is unlocked  
- ClosedLock - These prims will only be shown when the device is locked  