An accordion (or accordeon) fold is a alternating sequence of parallel mountain and valley folds.
To transform this into a capacitive sensor, two conductive surfaces are mounted on either side of a valley fold.

# Current working prototype/model

The following geometry has been implemented as the accordeon-fold. Different data types are required for working with the Simulating engines FEMM and CST, mainly that FEMM can only work with a twodimensional dxf file-format.

![Image containing drawn out measurments for the sensor, both lfat as well as explaining the nomenclature for the angles and file names](images/accordeon-measurements.jpg)

The 3d Model was created in blender v.2.93 with each section between fold lines as a separate plane-object. The planes inherit their position form their (lefthand in image) neighbor, as well as their neighbors inverted rotation, by means of a driver. The first plane inherits form an empty object. This way only the emptys rotation needs to be changed in order to "fold up" the model to the desired degree.

![Screenshot of the blender 3D model rotated by 40 degrees, the conductive areas are marked as orange in comparison to the fabric that is rendered grey](images/accordeon_blender_40.png)

The depicted rotation is by 40°, therefore the angle in the valley fold is 100°.
