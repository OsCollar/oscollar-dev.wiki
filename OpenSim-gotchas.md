## Never edit/compile worn scripts when on the hypergrid
We're speaking of scripts in attachments here. Either do that in your home grid, OR rez the object out and *then* edit/compile the script(s) inside. If you don't do this, then next session when you open the script, it will say asset not found!

## Never modify an attachment when on the hypergrid
The changes made won't stick when you relog, and will revert to the state before you started changing stuff. This also goes for object inventory!

One solution is to have your grid run with Hypergrid 1.5 and 'RestrictInventoryAccess = false'. This will also allow access to the #RLV folder on the hypergrid. OSGrid does this. Alternatively, when stuck with Hypergrid 2.0, only edit attachments when they are in 'My Suitcase'. Either way, the above warning of NOT editing/compiling scripts inside still applies!

## Non initialized global keys are not NULL_KEY
They are "" instead (an empty string). Always initialise global keys with NULL_KEY or another valid UUID!

## Vector not <0,0,0>
SecondLife: if (vMyVector)  
OpenSim: if (vMyVector != ZERO_VECTOR)  

## Is a key:
SecondLife: if ((key)sMyString)  
OpenSim: if ([osIsUUID](http://opensimulator.org/wiki/OsIsUUID)(sMyString))  

## Key not 00000000-0000-0000-0000-000000000000:
SecondLife: if (kMyKey)  
OpenSim: if (kMyKey != NULL_KEY)  

## More than one negate expression:
SecondLife: if (~Expr1 && ~Expr2)  
OpenSim: if ((~Expr1) && (~Expr2))  

## Replace a string within a string
SecondLife: llDumpList2String(llParseStringKeepNulls((sSource = "") + sSource, [sSearch], []), sReplace);  
OpenSim: [osReplaceString](http://opensimulator.org/wiki/OsReplaceString)(sSource, sSearch, sReplace, -1, 0);  
Since january 2023 [llReplaceSubString](https://wiki.secondlife.com/wiki/LlReplaceSubString) landed in OpenSim git, but we should keep using osReplaceString for the coming time (many grids/sims use old versions of OS)

## List has elements:
SecondLife: if (lMyList) or if (lMyList!=[])  
OpenSim: if (llGetListLength(lMyList) > 0)  

## List is empty:
SecondLife: if (lMyList==[])  
OpenSim: if (llGetListLength(lMyList) == 0)  

## Don't redeclare variables within scope (XEngine):
```
integer i = 3;
for ( ; ; ) {
    integer i = 4; // throws error in OpenSim
}
```

## String is not empty:
SecondLife: if (mystr)  
OpenSim: if (mystr!="")  

## llTarget, at_target(), not_at_target() (fixed in OpenSim >= 0.9.2.1)
When used in more than one script in the same object, triggers at_target and not_at_target in all scripts that have such events. LSL wiki states this should be limited to the script where the llMoveToTarget is used in. We work around this by explicitly checking for the handle and setting it to 0 when unused. Affects: oc_leash, oc_pet, oc_couples.

## OSSL functions
There are some interesting ossl functions but most can't be used in attachments because the threatlevel exceeds the default threatlevel of OpenSim (VeryLow).

## llMinEventDelay(float delay)
Either works somewhat at times > 0.5 or doesn't work reliably at all. Best to comment out this function.

## llSleep(float delay) (XEngine)
Will cause a lock on the sim's mainthread, causing lag. Avoid this as much as possible by using the timer instead. 

## Timers (XEngine)
Generally timers < 0.5 such as used by llSetTimerEvent() are not reliable. Will be improved once YEngine replaces XEngine in OpenSim, in which the default smallest value can be 0.1

## OSSL functions can throw a permission error, making the script not run (XEngine only)
When a used OSSL function is not enabled, it can throw a script error and make the script not run. [With YEngine we can use](http://opensimulator.org/wiki/YEngine) try() {} catch() {} and the script keeps running.

## CHANGED_OWNER never fires (XEngine only)
Work around that by checking g_kWearer against llGetOwner()

## Height changes with heel and platform at 100%

Height to add to the avatar | Shoe modifier

**0.08** | Heels 100%

**0.07** | Platform 100%

_If you have a layer show that's platform and heel at 100% add 0.08 + 0.07._