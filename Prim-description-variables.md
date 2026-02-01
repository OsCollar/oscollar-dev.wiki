These may be written in each prim's description. Multiple variables can be seperated by ~
```
nocolor~nohide~noshiny
```
# Collar/device

## Any prim
- ~~hidden~~ - Obsolete since 2026.01, prim will always remain invisible (alias for alpha~0.0)
- notexture - Makes this prim not available for texturing by the Themes extension
- nocolor - Makes this prim not colorable by the Themes extension
- nohide - don't touch this prim's alpha value when hiding/unhiding
- noshiny - used by the Themes extension
- noglow - don't touch this prim's glow value when hiding/unhiding
- ~~glow~f~~ - Obsolete since 2026.01, was used for restoring the prim when unhiding the collar. f is a float (0.0 - 1.0)
- ~~alpha~f~~ - Obsolete since 2026.01, was used for restoring the prim when unhiding the collar. f is a float (0.0=invisible - 1.0=solid)

## Leashpoint prim
- leashpoint - the leash particles will be rendered from a collar prim with the description 'leashpoint' to a owners' leashholder

