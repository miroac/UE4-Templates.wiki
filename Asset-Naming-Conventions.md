This page will cover the naming conventions used in the Template Project as well as recommended naming conventions for your projects going forward.

This page will start with the general structure of naming conventions, the folder structure for the templates, and than specific breakdowns for each asset type.

**NOTE:** This does not require you to rename any source assets, as naming conventions for publishing source files can change from studio to studio, from contractors, or from other external sources. It is highly recommended that when importing assets into Unreal that you follow naming conventions for assets inside the editor to reduce the naming size and rationalize your asset names.

***

***

# Standard Conventions

Each asset name will follow the same basic format:

**_AssetType_** _ **_AssetName_** _ **_UniqueID#_** _ **_AssetVariation_**

E.g.

| Asset Type | Asset Name | Unique ID # | Asset Variation | Full Name | Description |
| --- | --- | --- | --- | --- | --- |
| SM | Brick | 01 | N/A | SM_Brick_01 | First brick static mesh |
| SM | Brick | 02 | N/A | SM_Brick_01 | Second brick static mesh |
| T | Brick | 01 | D | T_Brick_01_D | First brick diffuse texture |
| T | Brick | 01 | N | T_Brick_01_N | First brick normal texture |

As shown above, not all asset will require a variation type as the Brick Static Mesh just required a version update, not a variation update.

So the full file name for the above assets would look like the following:

* SM_Brick_01
* SM_Brick_02
* T_Brick_01_D
* T_Brick_01_N

The type of variations to expect per asset type will be listed in the section specifically for the asset type in question later in this document.

***

***

# Asset Folders

Below we will list the folders for a standard project then the sub-folders you will create when making a new asset.

## General Folders

All folder paths listed below start from the Content Folder so Content/ will be omitted from the Folder Path section of the table below:

| Folder Path | Folder Description |
| --- | --- |
| Base/ | These folders are for storing assets used throughout the project |
| .../Blueprints/ | Here you will store universal Blueprints like Gamemodes and Game Instances |
| .../Materials/ | This will be where you store any master materials, functions, collections and material layers. |
| .../.../Collections/ | For all your material collection needs |
| .../.../Functions/ | For all your custom material functions |
| .../.../Layers/ | For all your Material Layers and their associated textures |
| .../.../Master/ | For storing all your Master Materials |
| .../Textures/ | For storing generic textures like noises that will be used in multiple materials |
| Characters/ | |
| .../NPC/ | |
| .../Player/ | |
| Cinematics/ | |
| Dev/ | This folder is for storing assets used as helpers for tools created in the engine. This folder is for in editor use assets only. This folder can also be used for personal experimentation folders for use user |
| Effects/ | |
| Environment/ | |
| .../Background/ | |
| .../Buildings/ | |
| .../Foliage/ | |
| .../HDR/ | |
| .../Landscapes/ | |
| .../Props/ | |
| .../Sky/ | |
| .../Water/ | |
| Gameplay/ | |
| Maps | |
| Marketplace/ | |
| PostProcess/ | |
| Sound/ | |
| UI/ | |
| Vehicles/ | |
| Weapons/ | |

