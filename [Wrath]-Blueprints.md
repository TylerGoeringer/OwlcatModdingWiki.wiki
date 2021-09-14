**Last Updated For Game Version: 1.0.2**

Almost anything you want to change in the game will involve _blueprints_. Blueprints are roughly what you'd expect: plans that describe how an in-game entity can be created and should behave. Entity is a loose term here: it could be a class, feat, spell, ability, item, dialog tree, area, etc.

# SimpleBlueprint

* **Code**: `Kingmaker.Blueprints`

This the root class for all blueprints in the game. For the most part this class isn't very interesting; it serves primarily to host four common elements:

* `name`
* `AssetGuid`
* `m_AllElements`
* `m_ValidationStatus`

`name` and `m_ValidationStatus` are largely irrelevant; `name` is used in relevant log events and `m_ValidationStatus` appears to be a feature used to validate the configuration of blueprints inside of the internal tool used for game development.

`AssetGuid` is discussed in this section, but look to *ElementsArray* in the next section for discussion of `m_AllElements`. The rest of the code in this class is there to handle serialization.

## AssetGuid

`AssetGuid` is a unique identifier used to fetch the blueprint from the game library. This is nearly always used in one of two ways:

```csharp
// Fetch shaken buff blueprint by GUID
SimpleBlueprint blueprint = ResourcesLibrary.TryGetBlueprint("25ec6cb6ab1845c48a95f9c20b034220");
BlueprintBuff shaken = blueprint as BlueprintBuff;

// Convert to a reference, see Kingmaker.Blueprints.BlueprintReferenceEx
BlueprintBuffReference shakenRef = shaken.ToReference<BlueprintBuffReference>();
```

The second use, converting to a reference, requires fetching the blueprint first. By writing a utility function and using `Kingmaker.Blueprints.BlueprintReferenceEx`, the code above can be simplified:

```csharp
BlueprintBuffReference shakenRef =
    BlueprintTool.Get<BlueprintBuff>("25ec6cb6ab1845c48a95f9c20b034220").ToReference<BlueprintBuffReference>();

public static class BlueprintTool
{
  public static T Get<T>(string guid) where T : SimpleBlueprint
  {
    var assetGuid = new BlueprintGuid(System.Guid.Parse(guid));
    SimpleBlueprint asset = ResourcesLibrary.TryGetBlueprint(assetGuid);
    T result = asset as T;
    if (result == null)
    {
      // Log an error here - the blueprint wasn't found or is of the wrong type.
    }
    return result;
  }
}
```

Blueprint references are used frequently to group blueprints such as spells in a spell list or bonus feats for a specific class.

# BlueprintScriptableObject

While there are other child classes of `SimpleBlueprint`, `BlueprintScriptableObject` is the most widely used. This class contains a property called `ComponentsArray` which contains most of the rules that define a blueprint's behavior.

## ComponentsArray

TODO: Fill in

## ElementsArray

TODO: Fill in