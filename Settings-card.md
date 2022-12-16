## Override the particle texture
Format for custom particles for the chain mode of the collar:

`
PARTICLE=C_Texture~(NAME OR UUID OF THE CUSTOM TEXTURE)~R_Texture~(NAME OR UUID OF THE CUSTOM TEXTURE)
`

After the change you must reset the collar scripts or weirdness are bound to happen.  

## Name and type of device
Creators can use DeviceName and DeviceType in the settings card. These are used mainly in dialogs. For example:  

`
GLOBAL=DeviceName~Neko Collar~DeviceType~Collar
`

A ring could be:  

`
GLOBAL=DeviceName~Pretty ring~DeviceType~Ring
`

Developers can use %DEVICENAME% and %DEVICETYPE% in dialogs and it will be substituted with what is defined in settings automatically.


## Custom lock and unlock sounds
LOCK=locksound\~MyLockSound\~unlocksound\~MyUnlockSound
If not set, will default to 'sound_lock' and 'sound_unlock' in object inventory.