# Fuse classes: #

### Contact ###
Detonates the missile when it hits any surface: the ground, a tank, a player...
    
**Ingame description:**    
`"This fuse triggers upon direct contact against solid surfaces."`

***

### Optical ###
Detonates the missile when any solid object is caught within a line traced in front of the missile.

**Ingame description:**    
`"This fuse fires a beam directly ahead and detonates when the beam hits something close-by."`    

**Configuration:**
* **Distance:** the length of the line traced in front of the missile.  Solid objects will only be detected when they are closer than this maximum range.

***

### Radio ###
Detonates the missile when the missile's target comes close enough, in any direction.    
This fuse requires Wire or Radar guidance - it will not work without one of these to provide a target.

**Ingame description:**    
`"This fuse tracks the guidance module's target and detonates when the distance becomes low enough."`    

**Configuration:**
* **Distance:** the maximum detonation distance, measured from the centre of the missile to the centre of the target.  The target must be at least this close to cause detonation.

***

### Timed ###
Detonates the missile when it hits a solid object, or after it has been flying for a user-defined length of time.

**Ingame description:**    
`"This fuse triggers upon direct contact, or when the timer ends."`    

**Configuration:**
* **Trigger Delay:** the amount of seconds that the missile must spend flying before it detonates.
