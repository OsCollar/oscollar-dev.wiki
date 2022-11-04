# Developer notes

## llTarget, at_target, not_at_target
In older OpenSim versions, probably before 0.9.1.*, when one script in a linkset sets up a target using llTarget, all other scripts in the linkset containing at_target and not_at_target events would be triggered as well. This is against LL spec, so we workaround by checking if it's our target handle and if not immediately return from those events. Scripts affected: oc_pet, oc_couples, oc_leash
