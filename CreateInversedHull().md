 public static GameObject CreateInversedHull (GameObject original, float size, Material materialThatRendersOnlyBackfaces)

Creates a copy of a gameobject, with scale increased by a specified amount, and with a specified material. This function is intended to aid in the creation of convex hulls, useful for highlighting objects. For best results, the inputted material should render only backfaces. Once this gameobject is created and modified, it will return it.

I'm not actually entirely sure this function works.

# Parameters

GameObject original: the gameobject you want copied

float size: the amount you want to increase the size by

Material materianThatRendersOnlyBackfaces: the material you want the new object to have