OverlapCone returns any colliders within a specified cone. It treats the cone essentially like a frustum, and really the function is intended to be used for cones of vision in AI character. It works essentially like OverlapSphere, only its a cone.

# PARAMETERS:

Vector3 position: The position of the cone - this is where the tip of the cone will be

Vector3 forwardDirection: the forward direction of the cone - should usually be whatever direction the widest end of the cone is in

float range: the height/length of the cone

float angle: the angle of the cone. This also effects cone width.