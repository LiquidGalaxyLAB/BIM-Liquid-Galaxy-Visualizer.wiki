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