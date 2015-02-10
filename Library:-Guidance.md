# Guidance classes: #

### Dumb ###
Nothing to see here:  keeps the missile flying straight while the motor is running and nothing else.

### Wire ###
Receives a user-defined position from the rack, and steers towards that position as long as it's within the missile's view-cone.    
The range of wire guidance is limited: the connection between the missile and the rack will break after 250 meters of separation.

### Radar ###
Finds a target towards the centre of the missile's view-cone, and then steers towards the target as long as it remains within view.    
Once the lock-on is broken, the missile will become dumb.