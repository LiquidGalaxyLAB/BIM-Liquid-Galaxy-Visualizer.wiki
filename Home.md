<p align="center">
    <img src="https://user-images.githubusercontent.com/43768274/186247822-6ffada21-7064-4c19-a650-ae1d99bc70d3.png" width="350" height="200"/>
</p>

[![GitHub license](https://img.shields.io/github/license/Naereen/StrapDown.js.svg)](https://github.com/LiquidGalaxyLAB/BIM-Liquid-Galaxy-Visualizer/blob/main/LICENSE)
[![Contributor Covenant](https://img.shields.io/badge/Contributor%20Covenant-2.1-4baaaa.svg)](code_of_conduct.md)
[![GitHub release](https://img.shields.io/github/release/LiquidGalaxyLAB/BIM-Liquid-Galaxy-Visualizer.svg)](https://github.com/LiquidGalaxyLAB/BIM-Liquid-Galaxy-Visualizer/releases/)
![Coverage](https://raw.githubusercontent.com/LiquidGalaxyLAB/BIM-Liquid-Galaxy-Visualizer/main/bim_visualizer_flutter/coverage_badge.svg?sanitize=true)

This is the documentation for the BIM Liquid Galaxy Visualizer, the tool that allows the visualization of BIM 3D models and metadatas on the Liquid Galaxy.

## Tutorials

- [How to export a 3D model from a revit file ?](Tutorials/FBX.md)
- [How to export a schedule from a revit file ?](Tutorials/Schedule.md)
- [How to get the unity asset bundle file of my model ?](Tutorials/AssetBundle.md)
- [How to get textures on my model with 3ds Max ?](Tutorials/Textures.md)

## General questions

### Why should i convert my model before upload into the app ?

The Unity engine allow us to open fbx models (format that are exported from revit), but only, manually eg. grabbing into the scene, and the idea is to open models dinamically, according we upload them.  
To open a model in a running scene we need to convert the model as an [AssetBundle](https://docs.unity3d.com/Manual/AssetBundlesIntro.html), so then, we can download the model using an http call and then load it inside the scene (that is running).

### Isn't possible to convert a model without unity installed ?

The model conversion serves to convert our model into an unity proprietary format, so, only unity can convert it. Its possible to convert using the Unity command line tool, but, is necessary to interact with the UI at least one time to activate the account personal key

### Why should i export the metadata (schedule) separately ?

Despiste the BIM idea of keep all the informations (structural plant, 3D model and schedules) in a single file, we cant extract each information via command line or then using an API. In the same way we export the 3D model its necessary to export the metadata (knowed by schedule in revit)

### Where can i find revit files ?

There are some tools that provides BIM files for different softwares, some examples are: [BIMBR](https://plataformabimbr.abdi.com.br/bimBr/#/objetos) and [BIMObject](https://www.bimobject.com/pt-br)