## OSCollar AO
OsCollar AO supports loading ZHAO notecards. It features a device button for easily accessing your collar menu, and a button for ground-sitting anywhere. It fully supports auto suspend-resume (OpenCollar and Lockguard protocols).

In old OpenSim versions, there was an issue where you had to turn off the AO before sitting on sit targets, or you wouldn't be properly animated. This has been fixed since OpenSim 0.9.2.2 (released march 2023). This bug affected any AO that uses server-side overrides with [llSetAnimationOverride()](https://wiki.secondlife.com/wiki/LlSetAnimationOverride), like OSCollar AO, Khaos, SmartAO, etc.

## ZHAO AO
There are many variants of ZHAO making the rounds in OpenSim, some more buggy than the other. When using a ZHAO AO, please update the core script to the 'seamless sit' variant; this will automatically disable the AO sit when sitting on a target that plays an animation.

Simply drop in the ZHAO-OSCollar Link script to have ZHAO cooperate with the collar. It will then suspend the AO when playing animations in the Poses menu, and suspend the AO while walking leashed (called antislide in the old days).

## Firestorm AO
Please don't use this, it's broken and only part of it works since the bridge is hardcoded not to ever be created/worn in grids other than SL. It is the bridge script that would do what OSCollar AO and the ZHAO-OSCollar Link script does; namely suspending and resuming the AO when needed.

If your only reason to use the built-in AO is because of [mantis 8366](http://opensimulator.org/mantis/view.php?id=8366), please consider applying the patch attached to that mantis for your own regions; or ask your grid/sim administrator to roll out the patch. It makes exploring the hypergrid way less dreadful for your visitors, since then they don't have to re-attach all their scripted attachments after teleporting to your region.