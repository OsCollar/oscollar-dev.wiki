# RLV->Outfits allow owners to redress the avatar.
In '#RLV/outfits' are all your outfits, each in their own folder.
In '#RLV/core' you can keep things that you always want to wear with any outfit.
So a basic setup looks like:
```
#RLV/
  Core/
    OSCollar AO
    My favourite hair
    Mesh body
    Mesh head
    Other HUDs etc
  Outfits/
    Outfitname1/
      Mesh heels (object)
      Mesh jacket (object)
      Mesh skirt (object)
      System tanktop (wearable, visible)
      Panties (object)
    Outfitname2/
      etc.
```

When changing an outfit to "My Outfit", the OSCollar AO is instructed to load a ZHAO-compatible notecard with the same name if found. If there is no notecard for a given outfit, the ZHAO notecard named "Default" is loaded instead (if not already active). This allows novelty outfits to have a specific AO.

# Protect core from stripping
You can make core protected from RLV detachment commands by adding (nostrip) to the folder name: Core (nostrip)

That way your body, head etc will never be accidentally stripped.

# RLV->Undress app (advanced users)
This allows an owner to strip a clothing by means of SmartStrip. It requires you to sub-folder each outfit, along with wearables (which may also be invisible).

The name wearable might sound confusing but is the official terminology, it means 'system clothes', or what some people call nowadays 'BoM clothes'. Wearables can have a regular texture, or the default transparent texture.

With mesh clothes, we can put an invisible wearable in the same folder. For example, an invisible 'Shirt' wearable combined with a mesh croptop. When the wearable shirt is stripped by a RLV command, the mesh croptop along with anything else in the folder of the shirt wearable will automatically be stripped as well.

A setup might look like:
```
#RLV/
  Core/
  Outfits/
    Outfitname1/
      Heels/
        Mesh heels (object)
        Smart shoebase (wearable, invisible)
      Jacket/
        Mesh jacket (object)
        Smart jacket (wearable, invisible)
      Skirt/
        Mesh skirt (object)
        Smart pants (wearable, invisible)
      Tanktop/
        System tanktop (wearable, visible)
      Underwear/
        Panties (object)
        Smart underpants (wearable, invisible)
    Outfitname2/
      etc.
```

Now, whenever a type of wearable is stripped through the RLV->Undress menu, everything else in the folder of the wearable is stripped too.

In summary: mesh clothing or sculpt objects (like sculpted armcuffs) can be stripped by stripping a system wearable (which may be invisible) in the same folder.