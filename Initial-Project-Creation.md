## Install Visual Studio and the Mod Template
In order to create the mod, we'll make use of an Owlcat NuGet template which will automate most of the tedious grunt work. Go to the [OwlcatNuGetTemplates](https://github.com/xADDBx/OwlcatNuGetTemplates) repository and follow the instructions in the readme to install the `wrathsoundvoicemod` template. If you already have Visual Studio installed then you can skip to the last three steps covering adding NuGet as a source, installation of the `Owlcat.Templates` package, and the creation of your project using the `wrathsoundvoicemod` template. The template not only creates the C# project, it also creates a Wwise project as well in the same folder.

## Customising Your Project
In the `<ProjectName>\<ProjectName>\` folder you'll find Info.json, which has been created with the basic details of your mod. You can edit this in a text editor like Notepad++. At a bare minimum, edit the `Author` field to add your name. You can also populate the `HomePage` and `Repository` fields if you plan to upload your mod to Nexus, Github, etc. You'll also want to change the `ManagerVersion` value to match whatever version of Unity Mod Manager you have installed. If desired, you can edit `DisplayName` to customise how the mod will appear in UMM. Don't change the `Id`, `AssemblyName`, or `EntryMethod` fields.

If you plan on uploading your mod to Github and don't want the Wwise project folder also being uploaded, open the `.gitignore` file in the project's root folder in a text editor like Notepad++, scroll to the bottom, and uncomment the line `WrathWwiseTemplate/` (note the trailing slash). This will result in only uploading the C# source code. By default only select Wwise files and folders are set to be ignored by Git.

## Open the C# Project Solution
Double click on `<ProjectName>.sln` in the base `<ProjectName>` folder to open the solution in Visual Studio. In the Solution Explorer panel on the right, click on the &#5125; icon to unfold the `ProjectName` section. Single click on `Main.cs` to open it. All of the mod's functionality is contained in this file. It tells Unity Mod Manager to load it, defines our custom Asks blueprint, and injects it into the game. 

If you look at the `static void AddAsksListBlueprint()` section, you'll see the Asks blueprint which comprises the majority of the file. If you previously examined one of the vanilla barks JBPs in a text editor then the structure will be very familiar to you. 

Find the following line at the top of the Asks blueprint definition:
```csharp
LocalizationManager.CurrentPack.PutString("<ProjectName>", "<ProjectDescription>");
```

The `<ProjectDescription>` is the string that will be shown in the character creator to describe your voiceset, so make sure that it looks correct.

Scroll right down to the bottom and find the line:

```csharp
BlueprintRoot.Instance.CharGen.m_MaleVoices = BlueprintRoot.Instance.CharGen.m_MaleVoices
```

If you plan on creating a soundset for male characters then you don't need to change anything. However, if you want to create a soundset for female characters then you need to change this line to:

```csharp
BlueprintRoot.Instance.CharGen.m_FemaleVoices = BlueprintRoot.Instance.CharGen.m_FemaleVoices
```

Save `Main.cs` if you edited it.

For a generic soundset, you shouldn't need to do anything more at this point than an initial Clean in Visual Studio to make sure the Assembly Publicize step takes place. Don't perform a Build yet or you'll get an error about missing files. If you wish to add additional AnimationEvents then that will require editing the blueprint in `Main.cs`, which will be covered later.
