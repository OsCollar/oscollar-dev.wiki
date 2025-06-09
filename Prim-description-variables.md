These may be written in each prim's description. Multiple variables can be seperated by ~
```
nocolor~nohide~noshiny~hidden~glow~0.2
```
# Collar/device

## Any prim
- hidden - prim will always remain invisible (alias for alpha~0.0)
- notexture - used by the Themes extension
- nocolor - used by the Themes extension
- nohide - used by the Themes extension
- noshiny - used by the Themes extension
- glow~f - used for restoring the prim when unhiding the collar. f is a float (0.0 - 1.0)
- alpha~f - used for restoring the prim when unhiding the collar. f is a float (0.0=invisible - 1.0=solid)

## Leashpoint prim
- leashpoint - the leash particles will be rendered from a collar prim with the description 'leashpoint' to a owners' leashholder

