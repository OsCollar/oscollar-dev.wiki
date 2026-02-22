## Permissions
Most creators choose either copy OR transfer but never both copy AND transfer:
* You don't want obsolete/bugged versions of your product in eternal circulation
* You don't want to give support on products that have been tampered with by a 3rd party (the redistributor)
* You don't want redistributors diverting traffic away from your store or distribution hub/region
* You want to receive a fair compensation for your product
* You don't want assets made in your name to be recycled by malicious actors, for example in self-replicating object spam attacks

It is up to you what perms you set on your work, but the collar/device *must* be *modifiable* for three reasons:
1. allow upgrading scripts with an updater
2. editing and replacing the .settings notecard
3. end users must be able to obtain the source code (scripts)

The GPL license states that if your product uses this code, your users are legally entitled to the source code, including any changes that you made. The best way to do this is making the scripts inside the product at least *modifiable*. Instead of this, you may also offer other methods to obtain the code such as linking to an online zipfile or git repository. Even printing the code out on paper or carving it in a clay tablet, to send it through snail mail is fully GPL compliant; and yes you may ask a modest S/H fee for that.

OsCollar does not check script perms, it would be pointless since users are granted the freedom to remove such checks or anything else they don't like due to the source code being open. The GPL makes no amends on what item permissions should be in cartoon worlds such as OpenSim.

## Creator kit
Please see res/creatorkit for a sample collar that can be imported via the OpenSim console:
```
load iar Firstname Lastname / yourpassword creatorkit.iar
```
You can use the sample collar as a base for your own product.

## Link order
When the device is rezzed, a pie of 5 slices (cores) will appear above the collar representing the core links. Wearing the device will hide the slices again. The root prim and the 5 core links are the minimum required:
- Link 1 - Root prim that holds most scripts. If your collar design is not rigged, it may be used as rootprim. If it is rigged, you'll have to use an invisible prim as rootprim since rigged attachments can not be clicked.
- Link 2 - Authoriser; Manages authorised and blocked people (oc_auth, sound_bass)
- Link 3 - Dialog; Any popup dialogs are handled by this core (oc_dialog)
- Link 4 - RLV; Handles all the RLV magic (oc_rlvsys)
- Link 5 - Settings; Storing and loading of settings (oc_settings, .settings)
- Link 6 - Animator; This takes care of all animations (oc_anim, oc_pet OR oc_couples, animations)  

Common options you can add:
- Floattext link (invisible, no inventory, used by the Titler App)
- Leashpoint link (invisible, no inventory, used by oc_particle, needs 'leashpoint' in the description). This is where the leash particles are drawn to. If missing, will draw leash to the rootprim.
- Bell link (used by the Bell App) - May be one or more prims
- Basic lock with link name 'Lock' - One or more prims
- Advanced lock with link names 'ClosedLock' and 'OpenLock' - One or more prims each

## Meshlabel
This is a mesh grid of up to 8 characters (materials) per mesh that the Label App can show a name on or any text. More than one mesh can be used for larger texts; take note with multiple labels, all labels need to contain the same amount of characters. So 2x8 is fine, but 1x8 combined with 1x4 will cause issues.

## Locks
For simple designs, just use Lock as prim name. For fancier designs use both OpenLock and ClosedLock:  
*Note these are in the name not description*  
* Lock - If there is just 1 lock design, use this in the lock prim names. Prims with this name will show when locked, and be hidden when unlocked.
* OpenLock - Prims with this name will only be shown when the device is unlocked
* ClosedLock - Prims with this name will only be shown when the device is locked