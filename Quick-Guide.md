# Before starting

In a terminal interface, change directory to the location of the DEMtoMC files (you will require `DEMtoMC.py`, along with the three `.blocks` files in the same directory. All other files are recommended, but not necessary).

DEMtoMC requires several python packages that are not included in the standard library. This means you will need to install them. To do this you can run the command `pip install -r requirements.txt`. **Note:** GDAL does not install through pip on windows (at time of writing), so it is recommended to download the `.whl` file from here: [[https://www.lfd.uci.edu/~gohlke/pythonlibs/#gdal]] and use `pip install <path>/<to>/<file>/<.whl file name>.whl`

If you wish to install the packages individually, the required packages are:
- numpy
- pandas
- PySide2
- anvil-parser
- GDAL


# Starting
In the terminal interface run `python DEMtoMC.py`. This will automatically open the GUI.

Optionally, the GUI can be initialised with a set of settings using `python DEMtoMC.py --config <.ini section>`, or can be run completely without a GUI using `python DEMtoMC.py --nogui --config <.ini section>`. To run without a GUI, all settings will need to be set in the `DEMtoMC.ini` file. If the `--config` option is not used, the `DEFAULT` sectio nof the `.ini` file will be used. The `.ini` file is generated on start up if none is found, with a `DEFAULT` section that has all appropriate settings needed. It is recommended to leave the default section as is, and create new sections as necessary. Each section should start with the header `[[<section name>]]`. This name can then be used to use those settings through the command line, or when loading settings in the GUI.

#Input Data
The input data for DEMtoMC is, on the most part, "Raster" images. These are a grid of pixels that contain a numerical value. There are a couple of essential requirements for these rasters:
- All rasters must have the same dimensions. That is if the underlying DEM is 2000x1000 pixels, all other rasters must also be 2000x1000 pixels.
- All rasters must be "single band". That is each pixel should contain a single value, rather than having a value for several colours, for instance.

The format of these rasters is not as constrained due to the power of GDAL, which DEMtoMC uses to interpret the raster files.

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
This is the file that defines the height of each location within the world, and will determine the shape of the land. Each cell of the DEM is the height of the ground. DEMtoMC then scales and rounds this data as appropriate.

#### [[Output Directory]] (Directory): `directory`
This is where the Minecraft region files will be saved (in [anvil format][1]). These can then be moved to the appropriate folder, which will be located at `./saves/<your world>/region`, within your minecraft folder (`%appdata%/.minecraft` on Windows, `~/Library/Application Support/minecraft` where `~` is your home directory on MacOS)

#### [[Classification Raster]] (Raster File: GDAL interpreted format): `classifier_file`
This is the file that will determine what block will be used at each location. Each cell of the file should contain a single integer, that corresponds to the desired block, as determined by the classifier raster dictionary. If no file is provided, the `top_block` will be used everywhere. This raster must be exactly the same size as the DEM.

#### [[Features Raster]] (Raster File: GDAL interpreted format): `features_file`
This is the file that determines where features are located and what blocks will be used. These blocks are placed relative to the `top_block` level. Each cell of the file should contain a single integer, that corresponds to the desired block, as determined by the features raster dictionary. If no file is provided, no features will be added. This raster must be exactly the same size as the DEM.

#### [[Feature Heights Raster]] (Raster File: GDAL interpreted format): `features_heights_file`
This is the file that determines how tall each feature is. Each cell should contain an number (not necessarily an integer), that corresponds to the desired height of the feature at that location above the ground level.

## Settings
#### [[Horizontal Scale]] (Integer): `scale_h`
This input determines how contracted the world is in the horizontal (x and z) directions. If the user enters `2` (the GUI input will show `1:2`, but the `DEMtoMC.ini` input should be an integer), the world will have half the number of blocks in the x and z directions as the input DEM has grid locations, i.e. 1/4 the number of blocks in total.

#### [[Vertical Scale]] (Decimal): `scale_v`
This input determines how contracted (or expanded, if the scale is less than 1) the vertical direction should be. As with the horizontal scale, the GUI input will show `1:<number>`, while the `DEMtoMC.ini` file should have the number entered directly, without the `1:`.

#### [[Vertical AutoScale]] (Checkbox, Boolean): `auto_scale`
Should Vertical AutoScale be used? This setting will ensure the DEM fits within the Minecraft world. If the scale entered for vertical scale would make the DEM fit, AutoScale will do nothing.

#### [[Water Level]] (Float): `water_level`
Sets the DEM height below which water should be added instead of the other blocks. This function can effectively be turned off by making this value very negative (The minimum value allowed in the GUI is -10000).

#### [[Baseline Height]] (Integer): `baseline_height`
How far above the bottom of the Minecraft world the zero point on the DEM should be. This function is used to ensure areas that would normally be at a high altitude can still fit within the Minecraft world with the need for impractically large scaling. This function can also be used to raise/lower the generated area above/below the surrounding world.

#### [[Main Block]] (Minecraft NamespacedId): `block_name`
The block to be used for the majority of blocks, excluding the top block at each (x,z) location.

#### [[Top Block]] (Minecraft NamespacedId): `top_block_name`
The block to be used for the highest y value at each (x,z) location, in the absence of a classifier raster. 

#### [[Use Half Blocks]] (Check Box, Boolean): `use_half_blocks`
Whether slabs should be used to increase the precision with which the DEM is replicated. This setting is ignored when a classifier raster is used. Instead, use half blocks in the classifier raster dictionary.

#### [[Half Block:]] (Minecraft NamespacedId): `half_block_name`
The slab to be used if half blocks are enabled.

### Forest
#### [[Add Forest]] (Check Box, Boolean): `use_forest`
Should forest (initially in the form of saplings) be planted. This determines whether forest is used at all times, that is, even if there is a forest raster provided.

#### [[Forest Period]] (Integer): `forest_period`
Determines how often a tree is planted. At each (x,z) location there is a 1/`forest_period` chance that a tree will be generated. This value is ignored if a forest period raster is provided. The location of trees is pseudo-random, meaning that, in theory, the user could experiment with different seed values to produce repeatable tree locations.

#### [[Use Large Trees]] (Integer): `use_large_trees`
Determines whether the large variants of spruce and jungle trees is used. This can be used even with a forest period raster.

#### [[Large Tree Period]] (Integer): `large_tree_period`
Determines how often a normal spruce or jungle tree is replaced with a large one. As with the forest period, the location of large trees is pseudo-random.

#### [[Tree Type(s)]] (List: Minecraft NamespacedIds): `tree_types`
This lists the allowed tree types to be used in creating a forest. Each list item should be the Minecraft. If left blank, `oak` is used.

#### [[Forest Period Raster]] (Raster File: GDAL interpreted format): `forest_period_file`  
This file determines how likely it is that a tree will be planted at a particular (x,z) location. The probability is the inverse of the value of the raster cell at that particular location, with any number less than or equal to 0 being considered as no trees, but the probability decreases as the value increases.

### Dictionary Files
A 'dictionary' tells the script how an input raster should be interpreted. Below is an example of an appropriate file, with the Id stored in the raster in the first column and the desired block's Minecraft NamespacedId in the second.

    1,stone
    2,grass_block
    3,gray_concrete

#### [[Classifier Raster Dictionary]] (Table, CSV File): `classifier_dict_file`
This dictionary determines how the classifier raster is interpreted.

#### [[Features Raster Dictionary]] (Table, CSV File): `features_dict_file`
This dictionary determines how the features raster is interpreted.


[1]: https://minecraft.gamepedia.com/Anvil_file_format
[2]: https://minecraft.gamepedia.com/Namespaced_ID