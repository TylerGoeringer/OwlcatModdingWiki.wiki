## Intro
This guide will go over the basics to creating a UI within Pathfinder: Wrath of the Righteous. This method can be used in Kingmaker as well though there are minor differences. It will detail on how to use Unity to layout the UI and how to reuse parts of the UI in game. A custom UI is usually a mixture of both.
## Basics of UI in Unity
In Unity's UI everything revolves around `RectTransforms` and `Components`. Transforms generally have parent and children transforms. Transforms can be thought of as a canvas where you will draw your elements such as buttons, text, etc. Components are scripts that tell the transform how to act such as filling the transform with content, dictating layouts, etc. This tutorial will go over the basics on how to create a simple UI in WotR. More advanced tutorials on how Unity UIs function can be found elsewhere. Unity 2019.4.26f1 is required for this tutorial, along with a CSharp IDE like Visual Studio.
### Unity Editor
1. Create a new unity project, ensure that it is set to 2019.4.26f1.
2. In the bottom right there is the Project window that shows the different folders.
3. There should be a folder labeled Assets, right click :: Create :: Folder :: Name it Scripts
4. Right click Scripts :: Create :: Folder :: Name it Editor
5. Right click Editor :: Create :: C# Script :: Name it CreateAssetBundles (this name is arbitrary, it can be named anything.)
6. Copy the following code into the C# script that was just created. This will add to the editor a way to create AssetBundles that can be imported into the game. AssetBundles will hold your prefabs, sprites, etc. The menu item Build AssetBundles has been added to the Assets menu.

```CS
using System.IO;
using UnityEditor;
using UnityEngine;

public class CreateAssetBundles : MonoBehaviour
{
    [MenuItem("Assets/Build AssetBundles")]
    static void BuildAllAssetBundles()
    {
        string assetBundleDirectory = "Assets/AssetBundles";
        if (!Directory.Exists(assetBundleDirectory))
        {
            Directory.CreateDirectory(assetBundleDirectory);
        }
        BuildPipeline.BuildAssetBundles(assetBundleDirectory,
                                        BuildAssetBundleOptions.None,
                                        BuildTarget.StandaloneWindows);
    }
}
```
7. Right Click Assets :: Create :: Folder :: Name it Sprites
8. Right Click Assets :: Create :: Folder :: Name it Prefabs
9. That concludes setting up the editor.
### Creating the UI
1. In the Hierarchy window right click on SampleScene :: Game Object :: UI :: Canvas :: Name it, for this tutorial it will be TutorialCanvas
> This will create a new canvas that we will be working on. This canvas is sacrificial as it wont be needed in the game but is needed in the editor to view the layout of the UI. 
2. Click 2D button in the scene tab, this will make it easier to view your UI.  Double clicking anything in the Hierarchy view will zoom in on that object. This will be handy when designing the UI. Double click TutorialCanvas now.
3. Right click TutorialCanvas :: Create Empty :: Name It, for this tutorial WeaponWindow
> On the right side in the inspector you should see an object with only a RectTransform in it. Set the size to 500 x 500, this will be the size of the window. This object will the root of our new UI, we will have to attach this object to a parent object in the game during runtime. This will be explained in detail later. From here on out how the UI is designed is subjective to the desired result along with how the designer prefers to organize things.
4. On WeaponWindow in the Hierarchy, create empty, name it Background.
5. This will be the background for our window. 
> It is desired in this project to have a background for our window. Having a background is not required. To ensure that it fits with the theme of the game we are going to pick an asset that is already in the game. Use Data Viewer or Object Explorer to find the name(s) of the asset you would want to use.
6. It has been decided that the background will be the same as the combat log background. It will be demonstrated how to find the name of the background image via Data Viewer. The process is similar for Object Explorer
7. Once you are in game, load a save or start a new game. 
>Since we are going to use an asset from the combat log it needs to be loaded first. Be aware that WotR sometimes does not load UI elements till needed, such as parts of the encyclopedia.  If you try to pull from that object and it is not loaded it will obviously fail. 
8. From the Data Viewer in the Unity Mod Manager window (ctrl+10 by default) click on the button Static Canvas. At the very top of the list you will see the component in blue letters below Object in purple letters, expand component. 
>The component you expanded is the **root** transform for static canvases. These include all the hud elements, service windows(inventory, encyclopedia, etc), dialogues, etc.  We are interested in HUDLayout.
9. Expand HUDLayout :: 