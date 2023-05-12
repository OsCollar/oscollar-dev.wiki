## Link order
- Link 1 - Root prim that holds most scripts. If your collar design is not rigged, it may be used as rootprim. If it is rigged, you'll have to use an invisible prim as rootprim since rigged attachments can not be clicked.
- Link 2 - Authoriser (oc_auth, sound_bass)
- Link 3 - Dialog (oc_dialog)
- Link 4 - RLV (oc_rlvsys)
- Link 5 - Settings (oc_settings, .settings)
- Link 6 - Animator (oc_anim, oc_pet, animations)  
These 6 links are the minimum: the root link and the 5 core links. Additionally you can add:
- floattext prim (invisible, no inventory, used by oc_titler)
- leashpoint prim (invisible, no inventory, used by oc_particle, needs 'leashpoint' in the description). This is where the leash particles are drawn to.

## Rez it out!
When the device is rezzed, a pie of 5 slices (cores) will appear above the collar representing the core links:

* Authoriser - Manages authorised and blocked people
* Dialog - Any dialogs are presented by this core
* RLV - Handles all the RLV magic
* Storage - Storing and loading of settings
* Animator - This takes care of all animations

Don't worry if you don't see all 5 slices. The "missing" slices are then LEDs that are part of the creators' device design.

Wearing the device will hide the slices again.

## Authorizer prim and blocklist prims
We store various data in texture uuid and texture offsets. If the object is a prim, it MUST have *some* hollow AND pathcut to make all sides ("materials") writable with a texture. When using a mesh object instead, make sure the mesh has 8 materials.

Owners, temp owners, trusted and group are stored on the authorizer prim, as well as related access settings (vanilla etc).

Any number of 'blocklist' prims can be linked or none at all. Each blocklist can hold 8 blocked people.

The core prims should have 'hidden' in the description unless they are LEDs. This is to cater for a edge case where a collar is made unhidden AND script loss occured (then the unhide function knows to keep those prims hidden).

## Remote
After 7.0.3, The pet button prim name changed from 'pet' to 'menu pet'

## Meshlabel
These used to be hardcoded to 6 characters (6 materials) but now can be any size up to 8 per mesh. When combining multiple labels, all labels need to contain the same amount of characters. So 2x8 is fine, but 1x8 and 1x4 will cause issues.

## Locks
For simple designs, just use Lock as prim name. For fancier designs use both OpenLock and ClosedLock:  
*Note these are in the name not description*  
- Lock - If there is just 1 lock design, use this in the lock prim names  
- OpenLock - These prims will only be shown when the device is unlocked  
- ClosedLock - These prims will only be shown when the device is locked  