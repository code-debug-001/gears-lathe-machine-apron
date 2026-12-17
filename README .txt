===============TIPS & CHALLENGES===============
FreeCAD :

> The plane on which the beginning sketch of the parts is drawn is very important in the long run. Parts inserted into assembly should already be in the correct orientation.

> For Additive Pipe, draw three or more reference sketches on datum planes to make something twisted like a worm gear.

> gltf export keeps each part of the assembly as separate objects

Blender :

> When using location transformation constraint, parent a single non-rotating object (object named "pivot" in this project) to all the objects to be moved and center that object to the 0,0,0 point of the Blender workspace

> When there are dotted lines from objects pointing to a point in the blender workspace in a newly imported object, select the objects and right click & parent > remove & keep transformations

> The Action Editor (from Dope Sheet) is used to view the keyframes of an individual animation. Once the action is pushed down to the NLA track, you cannot edit the keyframes.

> **Change rotation properties in object properties to XYZ Euler

> When animating target object, all the objects taking transformation constraint values from that target object needs to be individually baked into NLA tracks for it to be stored in gltf 

> **The error-free way to use NLA tracks is to first animate the whole scene. Then push down everything to the NLA track. Then, place the timer line on the end point of each animation and press Y to split the strip as per the animations. 

> **Name multiple NLA tracks the same to make it a single animation in the gltf file. 

> ** The universal way to fix NLA track glitches is the select the glitching objects individually and Object > Animation > Bake Action & then select the time frame of each animation & bake it. Then, keep try unticking/unticking both those new NLA tracks and existing NLA tracks. When it works, do not delete the redundant NLA tracks. Simply untick them.

> When exporting gltf, tick on "place all gltf animation at 0"
