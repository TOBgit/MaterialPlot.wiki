Welcome to the BEANS: Property Chart Plotter wiki! 

Here you will find information on the fundamental theory of this tool and a quick guide to its functions. 
***


## 1. Fundamental of property charts
Initially developed by [Mike Ashby](https://en.wikipedia.org/wiki/Michael_F._Ashby), property charts have been prevalently used in engineering, in particular, materials selection for engineering applications.

A quick introduction to property charts could be found [here](https://www.grantadesign.com/education/students/charts/). 

A comprehensive book about how to construct and use property charts could be found [here](https://www.elsevier.com/books/materials-selection-in-mechanical-design/ashby/978-0-08-100599-6).

Recent publications with materials property charts:
* Wegst, U., Bai, H., Saiz, E. et al. Bioinspired structural materials. Nature Mater 14, 23–36 (2015). https://doi.org/10.1038/nmat4089

## 2. A quick start guide
### Install libraries
Please run /Tools/setup_dependency.bat to install all required libraries.
### Loading .csv
Please refer to the **test.csv** files for the formatting of raw data. 

* **"Name"** and **"Type"** are **mandatory** columns. **"Type"** is the default column to categorize the imported materials into families when the dataset is first loaded. 
* All string/text columns can be used to categorize materials. Numeric columns with "_mean" and "_sd" will define the family bubbles' size. 
* Numberical columns without "_mean" and "_sd" can be used to calculate complex axis values, e.g. Modulus(mean with sd)/Density(mean without sd), but could not be plotted alone. 
* **"Color_R"**, **"Color_G"**, and **"Color_B"** are **mandatory** columns to define the color of the materials bubbles. A recommended approach to establish [color scheme](https://coolors.co/) is first to create a color palette representing a particular family, then generate the shades to color each materials or subset of materials.

A few notes of know limitation:

* Please make sure the Name of each material is unique; 
* Properties of repeating names will be averaged and could cause issues.
* Materials with missing properties, i.e. some columns without value, will be omitted from the list, and will not be plotted.

Click **Open CSV** to load the .csv files.

### Managing materials and families
Click **Manage Item**, either on the toolbar or above the list of materials, to add or delete materials.

Select criterion (text/string columns) in the dropdown menu to categorize the materials into families, then click **Refresh List** to refresh the **List of Materials**.

You can select/deselect materials and families to plot in the property chart in the **List of Materials**. 


### Generate materials bubble, family bubble, and selection line
Select items and families to be plotted
* The eye-like icon in the tree list enables the items or families will be plotted.
* Enable and disable items or families with multiple items are both possible.

Define Axes
* In **Axis select** tab, type in the terms of the axis, for example, Modulus/Density. 
* The accepted operators are: +, -, *, /, ^. Click **Refresh Plot** to change the axis. 
* The _sd with complex axis will be calculated based on [Uncertainties and Error Propagation](https://www.geol.lsu.edu/jlorenzo/geophysics/uncertainties/Uncertaintiespart2.html). 

Draw bubbles and lines
* Click **Generate** or **Clear** to the right of Material bubble or Family bubble to generate or clear the bubbles. 
* You can also click **Material Bubble** and **Family Bubble** in the toolbar to generate the perspective bubbles.
* Add/delete selection lines by clicking **Add Selection**/**Delete Selection** on top of the selection line list.
* Click **Generate** underneath the selection line list, or **Selection Lines** in the toolbar to plot the selection lines. Only the selected selection lines will be generated. 
* Click **Clear** underneath the selection line list to clear the lines on the plot. This would not delete the added lines on the list.

### Detailing of the property chart

Changing X and Y range
* You can input the range of X and Y on the Plot Property tab, then press Refresh. Please note that the Refresh ONLY works when both the ranges of X and Y are filled. 
* You can also use **shift** + **scroll wheel** of the mouse or **alt** + **scroll wheel** of the mouse to independently zoom in and out on X and Y axes.
* You can find the **Fit View** button in the **View** menu to configure the view to a proper range for all the data.

Bring a material bubble to the front
* You can do that by **control** + **left click** on the bubble.

### Export
Click **Capture** to export the chart you plotted.