Welcome to the BEANS: Property Chart Plotter wiki!
***

Here you will find information on the fundamental theory of this tool and a quick guide to its functions. 
### Fundamental of property charts
### A quick start guide
#### Preparing, loading and organizing data
##### Loading .csv
Please refer to the **test.csv** files for the formating of raw data. 

1)Please make sure the Name of each material is unique; 

2)Properties of repleating names will be averaged and could cause issue.

3)Materials with missing properties, i.e. some columns without value, will be omitted in the list, and will not be plotted.

Click **Open CSV** to load the .csv files.

##### Managing materials and families
Click **Manage Item**, either on the tool bar or above the list of materials, to add or delete materials.

Select criterion (text/string columns) in the dropdown menu to catagorize the materials into families, then click **Refresh List** to refresh the **List of Materials**.

You can select/deselect materials and families to plot in the property chart in the **List of Materials**. 


#### Generate materials bubble, family bubble and selection line
##### Define Axes
In **Axis select** tab, type in the terms of the axis, for example, Modulus/Density. The accepted operators are: +, -, *, /, ^. Click **Refresh Plot** to change the axis. Current version does not work for when one of the involved properties has no mean and sd values.

##### Draw bubbles and lines
Click **Generate** or **Clear** to the right of Material bubble or Family bubble to generate or clear the bubbles. You can also click **Material Bubble** and **Family Bubble** in the tool bar to generate the perspective bubbles.

Add/delete selection lines by clicking **Add Selection**/**Delete Selection** on top of the selection line list.

Click **Generate** underneath the selection line list, or **Selection Lines** in the tool bar to plot the selection lines. Only the selected selection lines will be generated. 

Click **Clear** underneath the selection line list to clear the lines on the plot. This would not delete the added lines on the list.

#### Detailing of the property chart

##### Changing X and Y range
You can input the range of X and Y on the Plot Property tab, then press Refresh.

You can also use **shift** + **scroll wheel** of the mouse or **alt** + **scroll wheel** of the mouse to independently zoom in and out on X and Y axes.

You can find the **Fit View** button in the **View** menu to configure the view to a proper range for all the data.

##### Bring a material bubble to the front
You can do that by **control** + **left click** on the bubble.

#### Export
Click **Capture** to export the chart you plotted.