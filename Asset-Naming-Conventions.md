This page will cover the naming conventions used in the Template Project as well as recommended naming conventions for your projects going forward.

This page will start with the general structure of naming conventions, the folder structure for the templates, and than specific breakdowns for each asset type.

**NOTE:** This does not require you to rename any source assets, as naming conventions for publishing source files can change from studio to studio, from contractors, or from other external sources. It is highly recommended that when importing assets into Unreal that you follow naming conventions for assets inside the editor to reduce the naming size and rationalize your asset names.

#### Contents

**[Standard Conventions](https://github.com/miroac/UE4-Templates/wiki/Asset-Naming-Conventions#standard-conventions)**

**[Asset Folders](https://github.com/miroac/UE4-Templates/wiki/Asset-Naming-Conventions#asset-folders)**

* [General Folders](https://github.com/miroac/UE4-Templates/wiki/Asset-Naming-Conventions#general-folders)

* [Maps](https://github.com/miroac/UE4-Templates/wiki/Asset-Naming-Conventions#maps)

* [Sub-Folders](https://github.com/miroac/UE4-Templates/wiki/Asset-Naming-Conventions#sub-folder-directories)

* [Marketplace Assets](https://github.com/miroac/UE4-Templates/wiki/Asset-Naming-Conventions#marketplace-assets)

**[Asset Types](https://github.com/miroac/UE4-Templates/wiki/Asset-Naming-Conventions#asset-types)**

* [Geometry/Meshes](https://github.com/miroac/UE4-Templates/wiki/Asset-Naming-Conventions#meshes)

** [Static Meshes](https://github.com/miroac/UE4-Templates/wiki/Asset-Naming-Conventions#static-meshes
)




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
| Characters/ | Here you will store all the character meshes, materials, textures and blueprints |
| .../NPC/ | This is for NPC and non-hero characters |
| .../Player/ | This is characters controlled by the player and other hero/main characters |
| Cinematics/ | This is for storing your cinematic Animation Sequences |
| Dev/ | This folder is for storing assets used as helpers for tools created in the engine. This folder is for in editor use assets only. This folder can also be used for personal experimentation folders for use user |
| Effects/ | This folder is for storing your particle systems, particle materials and any specific particle textures |
| Environment/ | This folder is for all your environment models and is broken into sub-sections for organisation |
| .../Background/ | Use this folder for background elements |
| .../Buildings/ | Use this folder for buildings and structural elements |
| .../Foliage/ | Use this folder for all your foliage |
| .../HDR/ | Use this folder for HDR images |
| .../Landscapes/ | Use this folder for Landscape Materials and Textures |
| .../Props/ | Use this folder for smaller props |
| .../Sky/ | Use this folder for Sky Materials and Textures |
| .../Water/ | Use this folder for Water Materials and Textures |
| Gameplay/ | This folder is for all your Gameplay elements for any runtime |
| Maps | This folder is for storing your persistent and sublevels |
| Marketplace/ | It is recommended that you use this folder for storing and marketplace assets so that it doesn't conflict or double up folders in your primary folders |
| PostProcess/ | This is for storing any post process materials, blueprint controllers and textures |
| Sound/ | For storing any sound and any other sound related assets |
| UI/ | This folder is for the UI assets such as UMG, textures, materials and even sound files |
| Vehicles/ | This folder is for storing your vehicle meshes, materials and textures |
| Weapons/ | This folder is for storing your weapon meshes, materials and textures |

## Maps

Maps should be organised together with their Master Level and all their associated Sub-Levels.

An example of this can be found below:

| Example Maps |
| --- |
| .../Maps/Scene_01/Sc_01_MasterMap |
| .../Maps/Scene_01/Sc_01_Terrain |
| .../Maps/Scene_01/Sc_01_Buildings |
| .../Maps/Scene_01/Sc_01_Lighting |
| .../Maps/Scene_01/Sc_01_Props |
| .../Maps/Scene_01/Sc_01_Effects |

Depending on your project and needs you should setup a naming convention that makes sense to your team/project requirements.

The above examples followed the naming convention shown below:

**_Map Folder_** _ **_Map Type_** - Naming Convention

**_Scene 01_** _ **_MasterMap_** - Breakdown of Master Map

**_Sc_01_** _ **_MasterMap_** - Master Map with abbreviations

## Sub-folder Directories

Each asset will have a main folder and a number of sub-folders based on what is required for that asset.

The sub-folders that you would create under the main folder for an asset can be found below:

| Main Folder Name | Sub-Folder Name | Assets to Store |
| --- | --- | --- | --- |
| ExampleName | Animations | |

Using some common sense it is obvious that the Main Folder could be for a specifically individual asset such as "Hero Character" or "Hero Statue", but it could also be used for grouping assets together that relate to each other such as "Swords", "Rocks", "Walls", etc.

An example of this can be seen in the images below as they would be organised in the Editor:

**_Individual:_**

[[images/singlefolders.gif]]

**_Grouped:_**

[[images/groupfolders.gif]]

## Marketplace Assets

Marketplace Packs should be deliberately separated from the rest of the project so that you can keep your projects organised without multiple overlapping folder structures causing conflicts.

***

***

# Asset Types

## Meshes

This section will outline the naming conventions for the standard types of Meshes/Geometry you would use in the editor.

The standard naming convention for these assets are as follows:

**_AssetType_** _ **_AssetName_** _ **_UniqueID#_** _ **_AssetVariation_**

| Asset Type | Asset Name | Unique ID # | Asset Variation | Description |
| --- | --- | --- | --- | --- |
| SM | ExampleName | 01 | N/A | This is for Static Mesh assets |
| DM | ExampleName | 01 | N/A | This is for Destructible Mesh assets |
| SK | ExampleName | 01 | N/A | This is for Skeletal Mesh assets that are assigned to a skeleton |
| SM | ExampleName | 01 | Skeleton | This is for Skeleton assets |
| SM | ExampleName | 01 | PhysicsAsset | This is for Physics Assets that are assigned to a skeleton |
| SM | ExampleName | 01 | N/A | This is for Static Mesh assets |

### Static Meshes

### Destruction Meshes

### Skeletal Meshes

### Alembic Caches


