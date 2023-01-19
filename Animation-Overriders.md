## OSCollar AO
OsCollar AO supports loading ZHAO notecards. It features a device button for easily accessing your collar menu, and a button for ground-sitting anywhere. It fully supports auto suspend-resume (OpenCollar and Lockguard protocols).

There was an issue in OpenSim where you had to turn off the AO before sitting on some objects. This is fixed since 2022-12-24 in OpenSim dotnet and master branches; so you would need to self-compile OpenSim until the next official OpenSim release. This bug affected any AO that uses server-side overrides with [llSetAnimationOverride()](https://wiki.secondlife.com/wiki/LlSetAnimationOverride), like OSCollar AO, Khaos, SmartAO, etc.

## ZHAO AO
There are many old versions of ZHAO making the rounds in OpenSim. When using such a version, please update the core script to the 'seamless sit' variant; this will automatically disable the AO sit when sitting on something that plays an animation. Or even better, upgrade to the server-side variant of the core script that uses [llSetAnimationOverride()](https://wiki.secondlife.com/wiki/LlSetAnimationOverride).

Simply drop in the ZHAO-OSCollar Link script to have ZHAO cooperate with the collar. It will then suspend the AO when playing animations in the Poses menu, and suspend the AO while walking leashed (called antislide in the old days).

## Firestorm AO
Please don't use this, it's broken and only part of it works since the bridge is hardcoded not to ever be created/worn in grids other than SL. It is the bridge script that would do what OSCollar AO and the ZHAO-OSCollar Link script does; namely suspending and resuming the AO when needed.

If your only reason to use the built-in AO is because of [mantis 8366](http://opensimulator.org/mantis/view.php?id=8366), please consider applying the patch attached to that mantis for your own regions; or ask your grid/sim administrator to roll out the patch. It makes exploring the hypergrid less dreadful, and way more pleasant; so you not have to re-attach all your scripted attachments after every teleport.