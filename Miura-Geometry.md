The Miura Geometry consists of a sheet that is subdivided into parallelograms, who's angle can differ. It is also sometimes called a chevron fold

# Current working prototype/model

The current working prototype is <blender-files/chevron.blend>. The dimensions are as specified in the following image. The acute angle of the parallelogram is 45°, one side length is 2cm, the other is sqrt(2)*2cm.
![](images/chevron_dimensions.pdf)


The blender file is structured to have two possible geometry arrangements, one is enabling a unit Cell of the Miura pattern, with four parallelograms. Conductors can be enabled too:
![](images/chevron_screenshot.png)

The other possible arrangement is a sheet of several of these unit cells. This is possible using so called geometry nodes and allows to specifiy the size of the sheet in number of unit cells.
![](images/chevronsheet_screenshot.png)