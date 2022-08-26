### Why should i convert my model before upload into the app ?

The Unity engine allow us to open fbx models (format that are exported from revit), but only, manually eg. grabbing into the scene, and the idea is to open models dinamically, according we upload them.  
To open a model in a running scene we need to convert the model as an [AssetBundle](https://docs.unity3d.com/Manual/AssetBundlesIntro.html), so then, we can download the model using an http call and then load it inside the scene (that is running).

### Isn't possible to convert a model without unity installed ?

The model conversion serves to convert our model into an unity proprietary format, so, only unity can convert it. Its possible to convert using the Unity command line tool, but, is necessary to interact with the UI at least one time to activate the account personal key

### Why should i export the metadata (schedule) separately ?

Despiste the BIM idea of keep all the informations (structural plant, 3D model and schedules) in a single file, we cant extract each information via command line or then using an API. In the same way we export the 3D model its necessary to export the metadata (knowed by schedule in revit)

### Where can i find revit files ?

There are some tools that provides BIM files for different softwares, some examples are: [BIMBR](https://plataformabimbr.abdi.com.br/bimBr/#/objetos) and [BIMObject](https://www.bimobject.com/pt-br)