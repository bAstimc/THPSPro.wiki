# Level collision (SkateSurfaceFlag)
Unfortunatly it was planned differently with an editor plugin and such but it seems that it isn't possible at all to edit basic components via IDetailCustomization. That would have ment just to install a plugin and done. Maybe there is another way to achieve this.
But here is the other way to edit the editor:

## Requirements
- Access to UE source code (https://www.unrealengine.com/en-US/ue-on-github)
- UE4_24 source code (https://github.com/bAstimc/UnrealEngine_Alcatraz/tree/4.24)
- VisualStudio 2017 Community Version or newer (https://visualstudio.microsoft.com/downloads/) - I used 2019 back then

## Setup
- Download the source code
- run setup.bat
  - if the error appears: cdn.unrealengine.com/dependencies/UnrealEngine... The remote server returned an error: (403) Forbidden. (WebException)
  - get this file `Commit.gitdeps.xml` from https://github.com/EpicGames/UnrealEngine/releases/tag/4.24.3-release and replace it in `engine/build/commit.gitdeps.xml`

- run GenerateProjectFiles.bat
  - if the error appears: GenerateProjectFiles ERROR: Unable to find a valid installation of Visual Studio.  Please check that you have Visual Studio 2017 or Visual Studio 2019 installed, and the MSBuild component is selected as part of your installation.
  - run VisualStudio Installer and add C++ Gaming + Universal libraries
- open UE4.sln in VisualStudio
- set solution configuration to Development Editor and your solution platform to Win64
- right click on UE4 target and build


## In the editor
You can add now the new flag to any static mesh. 
Only the static mesh component can use the collision. Skeletal meshes will ignore it (noticed on Airport NPCs).
In this game they used two states in physics scenes. The `Default` one is basicly the collision for the camera and `PlayerMovement` for the player/skater. Most times it is good to keep all the collision meshes in the `YourLevel_Markup` Level/Map Asset together at one place. 
Also name those meshes: `SM_MyMesh_Collision_Markup` and `SM_MyMesh_Collision_Markup_PlayerMovement`.
Additionally the collision preset has to be set as `CollisionMarkup`. 

![grafik](https://github.com/bAstimc/THPSPro/assets/2527400/99639567-0b17-40cb-90ae-d5095fa944ae)

The collision markup is checking the on faces used markup materials (`Shared/Materials/Markup`) and their corresponding AlcatrazPhysicalMaterials(`Shared/PhysicalMaterials`). 
- MI_Default_NotSkateable (orange)
- MI_Default_Skateable (blue)
- MI_Default_VertAir (pink)
- MI_Default_WallRide (purple)

![grafik](https://github.com/bAstimc/THPSPro/assets/2527400/e4f7f0b0-d69b-4154-b1c1-2d2e7e3ca087)
The blue material allows to skate on it with basic gravity. The pink one changes the gravity and is used on quarter pipes to bring the skater quicker back down. When NotSkateable and WallRide are used on floors, the player just floats on it. On rails it can be good but that depends on their build.

It isn't necessary to use those original ones. The game needs the PhysicalMaterial to decide what happens/allow to the player on that surface. It is easier to just point at those existing materials.

The static mesh asset has to use the collision complexity `complex collision as simple` otherwise the basic UE4 collision won't be there if you haven't created UCX meshes by hand.