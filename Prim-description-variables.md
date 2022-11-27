These may be written in each prim's description
Multiple variables can be seperated by ~
```
notexture~nocolor~nohide~noshiny~hidden
```
# Collar/device

## Any prim
- hidden - prim will always remain invisible (alias for alpha=100)
- notexture - used by the Themes extension
- nocolor - used by the Themes extension
- nohide - used by the Themes extension
- noshiny - used by the Themes extension
- glow=f - used for restoring the prim when unhiding the collar. f is a float (0.0 - 1.0)
- alpha=i - used for restoring the prim when unhiding the collar. i is an integer (0 - 100) (TBI)

## Leashpoint prim
- leashpoint - the leash particle will go from a collar prim with 'leashpoint' to a leashholder prim with 'leashholder' in the prim description

## Authorizer prim (oc_auth)
- LED - including this in the desc will lit the prim up and glow when communicating.

## Dialog prim (oc_dialog)
- LED - including this in the desc will lit the prim up and glow when communicating.

## RLV prim (oc_rlvsys)
- LED - including this in the desc will lit the prim up and glow when communicating.

# Leash holder
- leashholder - the leash particle will go from a collar prim with 'leashpoint' to a leashholder prim with 'leashholder' in the prim description. Not having a prim in the holder with this description will have the leash particle go to avatar center (of the dominant)