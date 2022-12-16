## Override the particle texture
To set custom particle textures for the chain and silk mode of the collar leash:  

`
PARTICLE=C_Texture~(NAME OR UUID OF THE CUSTOM TEXTURE)~R_Texture~(NAME OR UUID OF THE CUSTOM TEXTURE)
`

After the change you must reset the collar scripts or weirdness are bound to happen. If not set, defaults to the 'leash_chain' and 'leash_silk' textures in object inventory.

## Name and type of device
Creators can use DeviceName and DeviceType in the settings card. These are used mainly in dialogs. For example:  

`
GLOBAL=DeviceName~Neko Collar~DeviceType~collar
`

A ring could be:  

`
GLOBAL=DeviceName~Pretty ring~DeviceType~ring
`

Developers can then use %DEVICENAME% and %DEVICETYPE% in menu code and they will be substituted with what the collar creator defined in settings. If not set, will default to name 'Collar', type 'collar'

## Custom lock and unlock sounds
To override the default lock and unlock sounds:

`
LOCK=locksound\~MyLockSound\~unlocksound\~MyUnlockSound
`

If not set, will default to 'sound_lock' and 'sound_unlock' in object inventory.