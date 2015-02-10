# Guidance classes: #

### Dumb ###
Nothing to see here:  keeps the missile flying straight while the motor is running and nothing else.
    
**Ingame description:**    
`"This guidance package is empty and provides no control."`

***

### Wire ###
Receives a user-defined position from the rack, and steers towards that position as long as it's within the missile's view-cone.    
The range of wire guidance is limited: the connection between the missile and the rack will break after 250 meters of separation.

**Ingame description:**    
`"This guidance package reads a target-position from the launcher and guides the munition towards it."`

***

### Radar ###
Finds a target towards the centre of the missile's view-cone, and then steers towards the target as long as it remains within view.    
Once the lock-on is broken, the missile will become dumb.

**Ingame description:**    
`"This guidance package detects a target in front of it when launched, and guides the munition towards it."`