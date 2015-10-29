# Guiding missiles

In this tutorial, we will be looking at the specifics of setting up your missile racks to use guidance systems. I'm assuming you are familiar with wiremod and have read about the various [guidance classes](https://github.com/Bubbus/ACF-Missiles/wiki/Library:-Guidance). If you haven't, do that first.

***

### Wire / Laser Guidance

Both of these packages use a position vector to determine where they need to hit. In order to link these racks up, simply wire the `Target Pos` vector input to the device of your choice - be it an E2, a GPS, a laser pointer, or any other device that outputs a vector. If the vector input turns invalid during flight, the missile will become unguided, akin to the "Dumb" guidance package.

Both the wire and laser package use world coordinates for the position, however most wiremod devices already use this format. Additionally, if you're unsure whether your targeting systems work properly, attempt to visualise the returned position. Worst case scenario is you're targetting that armour plate at the front of your tank, essentially making you the target!

Also, keep in mind that with the wire guidance, the missile must be within the rack's field of view, otherwise the guidance will break. With the laser guidance, the target position must be within the missile's field of view.

When using these packages, the `Target Ent` entity input is ignored. You do not need to wire it up.

***

### Radar Guidance

This package requires you to wire the `Target Ent` entity input to a valid entity output, such as an E2, a target finder, an entity marker, or anything else that outputs an entity. If the entity turns invalid during flight, the missile will become unguided, akin to the "Dumb" guidance package.
As with the above guidances, make sure you're locking onto the right target before firing, or you could find yourself blowing your own aircraft up by accident!

Remember that the target must be within the rack's field of view upon firing. Afterwards, the missile takes over, and must have the target in its own field of view.

When using this package, the `Target Pos` vector input is ignored. You do not need to wire it up.

***

### Tips:
* When changing guidance packages, check if you need to rewire the inputs, as some use `Target Pos` while others use `Target Ent`.
* If your missiles simply refuse to be guided, make sure you have the correct guidance package selected in the menu. Refresh your ammo crates to apply it, then unload and reload your racks. Your new missiles should now be guided (assuming you wired the appropriate inputs up correctly).
* When using wire and laser guidance, do not worry about leading the target. The missile code will take care of that autonomously. All you need to do is pass the target's position to your racks.