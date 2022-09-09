### Exporting 3D View as .fbx from revit file

A revit file could contains the structural plant, the 3D view and the schedules (metadatas) of a building.

Before export the 3D view we need to download and install the [Revit](https://www.autodesk.com.br/products/revit/free-trial).

After install the Revit open the .rvt file with it. To be able to create schedules on the future, the file should be of a model eg .rvt and not family eg .rfa

![Import RVT](https://user-images.githubusercontent.com/43768274/187494305-85934a6e-083f-4263-b47b-7f5f2b5b307f.png)

To preview the 3D view tap into View -> 3D View

![3D View](https://user-images.githubusercontent.com/43768274/187494300-df1cedad-bfbf-4d37-bafa-ff19bc56946a.png)

Finally, to export the view go into File -> Export and then choose FBX. Save you file into your preferred directory and that's all

![Export FBX](https://user-images.githubusercontent.com/43768274/187494313-f78821f8-01cf-4e4a-a3e8-a3d4d742646a.png)

### Generating Unity AssetBundles

First we need to download the Unity. Use the [Unity Hub](https://unity3d.com/pt/get-unity/download) tool to install the most recent version of Unity

After installing Unity, clone this repository using the following command in a command line terminal

```
git clone https://github.com/LiquidGalaxyLAB/BIM-Liquid-Galaxy-Visualizer
```

Open the `BIMVisualizerUnity` directory with the Unity HUB

Inside the projects tab create a `Models` directory and put the file to be converted inside it

![Models](https://user-images.githubusercontent.com/43768274/186968933-3ffd73f3-bbc0-425e-b56d-3f399ae943ee.png)

Convert the model by going into Assets -> Build AssetBundles

The model AssetBundle is the one with no extension, available at the AssetBundles directory

![AssetBundles](https://user-images.githubusercontent.com/43768274/186969297-6bd259c0-1694-47d4-a8ca-55b7975b9ad1.png)

### Getting texture on FBX model with 3ds Max

Sometimes the model loads without texture on Unity, this is due an incompatibility between Revit textures and Unity textures. To fix this problem (in most of the cases) we can use the 3ds Max software that is an 3d modelling software.

First we need to download and install the [3ds Max](https://www.autodesk.com.br/products/3ds-max/overview)

After installing the 3ds Max, import your fbx model going into File -> Import 

![Import](https://user-images.githubusercontent.com/43768274/186971161-42838314-ee9c-4a1d-b8bb-a8d4db945186.png)

When importing a model an window is showed, we can just press ok, then after it will be showed the model perspectives

![Perspectives](https://user-images.githubusercontent.com/43768274/186971505-99531f2a-6c74-42c1-bde0-98ec238794cc.png)

To expand some view just tap on the plus icon and then on expand

To convert the textures, go into Rendering -> Render, above Render button choose production, select one of the render presets and then click on Render

![Render](https://user-images.githubusercontent.com/43768274/186971830-8db52f4d-526d-4561-9e30-7272b631823e.png)

After render the model, export it going into File -> Export

Now (in most of the cases) the model should load with textures on Unity

### Export a revit schedule

Revit allow us to view each property of the elements inside a project in tabular format and we can export these data in .csv format

To create a schedule we can go into View -> Schedules -> Schedule/Quantities

![Create Schedule](https://user-images.githubusercontent.com/43768274/187514661-33358d91-587d-48c0-ad1e-1c4e98dd3ad1.png)

Then it's necessary to select a category

After select a category we can choose the fields that will be showed into the table. This project has compatibility with the following fields: elementID, family, type, length, baseLevel, baseOffset, topLevel and topOffset. The only mandatory field is the elementID

![Category Fields](https://user-images.githubusercontent.com/43768274/187514854-79075c94-1567-4389-80f4-1312f749e33a.png)

Now with the schedule created we can export it in .csv format, but we have a problem. In this state we cannot link each row of the schedule with the element inside the Unity scene

![Schedule](https://user-images.githubusercontent.com/43768274/187515515-211c4968-2672-4e1f-a158-20a5823fb42f.png)

When a revit .fbx model is imported into the Unity it can be seen that the name of each element has an [ID]

![Unity FBX](https://user-images.githubusercontent.com/43768274/187515698-570ff8bd-d84d-4f28-bd86-3bbea39d20c8.png)

A way of link the .csv data with the Unity element is by using this ID, so, before export the data we need to add the id into the schedule. For default, the element id isn't available into the fields list when we're creating a schedule but it's possible to add it

Into the Project Parameters, located into the Manage window it's possible to add new fields to the project

![Project Parameters](https://user-images.githubusercontent.com/43768274/187515922-718da4bf-7d61-4fc5-9f3e-cafd26f8de75.png)

On Parameter Properties we set the elementID as the field name, number for the type and then we check all categories. After create the field they will be available on the fields list when creating a schedule

![Parameter Properties](https://user-images.githubusercontent.com/43768274/187516065-a5569c3f-4f23-4bf3-98b9-571b26de8fea.png)

Now we have the elementID field, but is empty inside the schedule. To fill the elementID we can use the Dynamo DB that is already available inside the Revit

![Schedule W/ ID](https://user-images.githubusercontent.com/43768274/187516224-4b1b0a5f-be75-4f8a-9cbf-8b1751d12eae.png)

At Manage->Dynamo open the Dynamo DB and then start a new project. Create the following structure into the Dynamo DB by searching each component into the library search. Into the category we need to select the category in which will be added the id

![Dynamo Structure](https://user-images.githubusercontent.com/43768274/187516504-d3b12386-9c7e-4ba3-bcdb-8b689fe7c6e0.png)

After create the structure save the file. Now the schedule should contain the elementID value for each row

Now that is all ready, we can export the data by going into File -> Export -> Reports -> Schedule.

![Export Reports](https://user-images.githubusercontent.com/43768274/187516858-1d9ca94c-7b6d-410e-99f9-6f34dc8c3097.png)

Unmark the Export title and Export Group headers, footers and blank lines options and confirm

![Schedule Settings](https://user-images.githubusercontent.com/43768274/187516860-37022ee2-701e-4f9e-be61-aeb00bddc8d5.png)

Now the file is almost ready. Before upload it in the app, open the file in a text editor and format the header to be in [Camel Case](https://pt.wikipedia.org/wiki/CamelCase) format, this means, remove the space and the first capital letter, so in this way, the app can identify the columns name