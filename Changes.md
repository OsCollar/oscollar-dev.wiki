# 2026.11.09 - Changes since 2026.10.24
* Device: Accurate automatic shoe offset calculation with poses (oc_anim)
* Device: More changes for impossible access to #RLV while on the hypergrid (oc_folders, oc_rlvsuitcase)
* Undress apps: More changes for impossible access to #RLV while on the hypergrid (oc_undress)

# 2026.10.24 - Changes since 2026.03.06
* Device: Disable access to #RLV folder while on the hypergrid (due to Suitcase)
* Bell app: Fix bell only rings once when moving after login

# 2026.03.06 - Changes since 2026.02
* Device: Make allowattach and smartstrip options work in Relay menu
* Device: Safewording (RLV) no longer shows error 'invalid key passed to llInstantMessage'
* Device: Change version check to new git location

# 2026.02 - Changes since 2025.12
* Device: Hide/unhide function works more rigid and is better able to recover from script resets
* Device: With the new hide/unhide; glow=x, alpha=x, and hidden are no longer needed in (some) prim descriptions
* Device: The Meshlabel App now displays the label text correctly
* Device: Correct drama message when detached while locked (by turning off rlv)
* Device: Make switching outfits more failsafe (oc_rlvsuite)
* Remote: Owner's HUD has been renamed back to Remote
* Legacy Collar: The legacy collar available inworld had to be rebuild by re-uploading the mesh labels; the old ones where reporting the wrong number of faces due to being uploaded on a very old/buggy OpenSim back in the day. Check [the OpenSim mantis](http://opensimulator.org/mantis/view.php?id=9035) for the fine technical details.
* Creatorkit: A sample collar is now provided in the form of an inventory archive

# 2025.12 - Changes since 2025.05
* AO and Device: Heel height is now calculated accurately (normalization)

# 2025.05 - Changes since september 2023
* Device: Re-apply rlv restrictions on login
* Device: Settings now store in linksetdata instead of as texturedata, with fallback to/from a backup notecard (depends OpenSim 0.9.3.1)
* Device: Delete old settings notecard before saving new one
* Device: Do away with LED code
* Device and AO: Total rework of heel (shoes) calculation (depends OpenSim 0.9.3.1)
* Device: Posing through the prefix command is case sensitive again for performance
* Device: On runaway, attempt to rewrite the settings card without owners or else remove it (after giving a copy of the card to the wearer)
* Device: Script engine info is replaced by simulator info since only YEngine is supported in OpenSim 0.9.3 onwards
* AO: Store on/off state for when relogging
* AO: Optimize rlv detection
* Use yyyy.mm for version from now on instead of yyyy.mm.dd
* Various memory savings and changes on recovery from state loss

# 2023.09.06 - Changes since 2018
* Authoriser stores stuff (owner, trusted etc) to the linkset, not notecard
* Heelsize (if worn) is taken into account with animation offsets (AO+collar)
* Nearly all artwork assets have been replaced with new originals
* New (optimized) relay is now the default, smartstrip re-enabled
* Relay has option to always allow attaching things even when restrained/stripped
* When rezzed, the core prims show visibly as in pie-slices (if the slice is not a LED)
* Persistant blocklist as big as 8 times the number of blocklist prims linked (default 8x2 slots)
* All known XEngine/YEngine incompatibilities mitigated
* Better persistence of settings on AO and Owners HUD, including button layout
* Owners HUD shows the initial of the sub's name if no photo is found
* Updater/installer autodetects installation type
* Retire Bookmarks apps because of mantis 8366 and hypergrid-woes
* Grabbypost is now fully working (ported from OC 3.x)
* Better looking ribbon (silk) particles
* Do a distance check before re-leashing
* Fix AO HUD position on recent OpenSim builds

