
# Inputs
Below each of the inputs accepted are listed. These input can be provided through the GUI or through the `DEMtoMC.ini` file.
### Input Types:
**Raster File:** A grid-based data-set.  
**Directory:** A normal directory.  
**Integer:** a whole number.  
**Decimal:** any real number in decimal form.  
**Check Box:** a check box, which can be checked or unchecked.  
**Boolean:** `True` or `False`, although `y`,`yes`,`t`,`1`, and all capitalisations of these, are accepted as `True` and anything else as `False`.  
**[Minecraft NamespacedId][2]:** the internal Id used in minecraft for an block or item.  
**List:** a comma separated list, e.g. `oak,spruce,dark_oak`.  
**Table:** a table of values, editable in the GUI.  
**CSV File:** a csv file of the specified format.

## Input/Output
The inputs below are list as follows: **Name (Input Type [where applicable: ,`.ini` file input type]): `variable_name`**.

#### [[DEM (Digital Elevation Model) File]] (Raster File: GDAL interpreted format): `file`
This is the file that defines the height of each location within the world, and will determine the shape of the land.

#### [[Output Directory]] (Directory): `directory`
This is where the Minecraft region files will be saved (in [anvil format][1]).

#### [[Classification Raster]] (Raster File: GDAL interpreted format): `classifier_file`
This is the file that will determine what block will be used at each location. If no file is provided, the `top_block` will be used everywhere.

#### [[Features Raster]] (Raster File: GDAL interpreted format): `features_file`
This is the file that determines where features are located and what blocks will be used. These blocks are placed relative to the `top_block` level.

#### [[Feature Heights Raster]] (Raster File: GDAL interpreted format): `features_heights_file`
This is the file that determines how tall each feature is.

## Settings
#### [[Horizontal Scale]] (Integer): `scale_h`
This input determines how contracted the world is in the horizontal (x and z) directions. If the user enters 2, the world will have half the number of blocks in the x and z directions as the input DEM has grid locations.

#### [[Vertical Scale]] (Decimal): `scale_v`
This input determines how contracted (or expanded, if the scale is less than 1) the vertical direction should be. 

#### [[Vertical AutoScale]] (Checkbox, Boolean): `auto_scale`
Should Vertical AutoScale be used?

#### [[Water Level]] (Float): `water_level`
Sets the DEM height below which water should be added instead of the other blocks.

#### [[Baseline Height]] (Integer): `baseline_height`
How far above the bottom of the Minecraft world the zero point on the DEM should be.

#### [[Main Block]] (Minecraft NamespacedId): `block_name`
The block to be used for the majority of blocks, excluding the top block at each (x,z) location.

#### [[Top Block]] (Minecraft NamespacedId): `top_block_name`
The block to be used for the highest y value at each (x,z) location.

#### [[Use Half Blocks]] (Check Box, Boolean): `use_half_blocks`
Whether slabs should be used to increase the precision with which the DEM is replicated.

#### [[Half Block:]] (Minecraft NamespacedId): `half_block_name`
The slab to be used if half blocks are enabled.

### Forest
#### [[Add Forest]] (Check Box, Boolean): `use_forest`
Should forest (initially in the form of saplings) be planted.

#### [[Forest Frequency]] (Integer): `forest_freq`
Determines how often a tree is planted. At each (x,z) location there is a 1/`forest_freq` chance that a tree will be generated.

#### [[Use Large Trees]] (Integer): `use_large_trees`
Determines whether the large variants of spruce and jungle trees is used.

#### [[Large Tree Frequency]] (Integer): `large_tree_freq`
Determines how often a normal spruce or jungle tree is replaced with a large one.

#### [[Tree Type(s)]] (List: Minecraft NamespacedIds): `tree_types`
This lists the allowed tree types to be used in creating a forest. Each list item should be the minecraft. If left blank, `oak` is used.

#### [[Forest Density Raster]] (Raster File: GDAL interpreted format): `forest_period_file`  
This file determines how likely it is that a tree will be planted at a particular (x,z) location. The probability is the inverse of the value of the raster cell at that particular location, with any number less than or equal to 0 being considered as no trees, but the probability decreases as the value increases.

### Dictionary Files
This 'dictionary' tells the script how the input raster should be interpreted. Below is an example of an appropriate file, with the Id stored in the raster in the first column and the desired block's Minecraft namespacedId in the second.

    1,stone
    2,grass_block
    3,gray_concrete

#### [[Classifier Raster Dictionary]] (Table, CSV File): `classifier_dict_file`
This dictionary determines how the classifier raster is interpreted.

#### [[Features Raster Dictionary]] (Table, CSV File): `features_dict_file`
This dictionary determines how the features raster is interpreted.


[1]: https://minecraft.gamepedia.com/Anvil_file_format
[2]: https://minecraft.gamepedia.com/Namespaced_ID