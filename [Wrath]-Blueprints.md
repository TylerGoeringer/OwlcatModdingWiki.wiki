**Last Updated For Game Version: 1.0.4**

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

* **Code**: `Kingmaker.Blueprints`

While there are other child classes of `SimpleBlueprint`, `BlueprintScriptableObject` is the most widely used. This class contains a property called `ComponentsArray` which contains most of the rules that define a blueprint's behavior.

## ComponentsArray / BlueprintComponent

* **Code**: `Kingmaker.Blueprints.BlueprintComponent`

Specific blueprint sub-classes have some custom behavior and fields, but most basic game mechanics and interactions are defined through the use of blueprint components. As a simple example, here is the code for the `AddSpellSchool` component:

```C#
[AllowedOn(typeof(BlueprintBuff), false)]
[TypeId("373361accb91426f9fd87ac84ae34ba0")]
public class AddSpellSchool : BlueprintComponent
{
  public override void ApplyValidation(ValidationContext context)
  {
    base.ApplyValidation(context);
    if (this.School == SpellSchool.None)
    {
      context.AddError("School is not specified", Array.Empty<object>());
    }
  }

  public SpellSchool School;
}
```
Based on the name the use of this component is clear: it defines the spell school associated with that blueprint. Notice that the only thing inside of this component is `ApplyValidation()` and the `School` property. Neither is generic, and `BlueprintScriptableObject` only has a container with references to `BlueprintComponent`. How then, is this component actually used?

The answer lies in `Kingmaker.Blueprints.BlueprintExtenstions`:
```C#
public static void CallComponents<T>(this BlueprintScriptableObject blueprint, Action<T> action) { }

public static T GetComponent<T>(this BlueprintScriptableObject blueprint) { }

public static IEnumerable<T> GetComponents<T>(this BlueprintScriptableObject blueprint) { }
```
`BlueprintComponent` doesn't define common functions implemented in child classes; instead it is as a container for a wide variety of component behavior that can be easily queried by the game to implement a blueprint. In the case of `AddSchoolComponent`, it is called in `Kingmaker.UnitLogic.Mechanics.MechanicsContext`:
```C#
if (this.SpellSchool == SpellSchool.None)
{
  AddSpellSchool component3 = this.AssociatedBlueprint.GetComponent<AddSpellSchool>();
  this.SpellSchool = ((component3 != null) ? component3.School : SpellSchool.None);
}
```
`MechanicsContext` deserves its own discussion, but in short it is a container for contextual information related to a game event such as a character casting a spell.

Because components are used this way, it's not always obvious how a component achieves an effect. To understand it you need to look at specific fields and functions provided by a component and see where they are referenced. Not all components will be completely unique in the way they're used; intermediate component classes or interfaces define common behavior and usage.

For example, `Kingmaker.UnitLogic.Abilities.Components.Base.IAbilityTargetRestriction`:
```C#
public interface IAbilityTargetRestriction
{
  bool IsAbilityRestrictionPassed(AbilityData ability);

  string GetAbilityRestrictionUIText();
}
```
Several components implement this interface which determines whether a given target is valid for an ability. If you were to look for usages of `IsAbilityRestrictionPassed()` in an implementation of this interface, nothing would show up in dnSpy. Instead you need to look for usages of the interface method.

### Usage Restrictions

Notice the first attribute on `AddSpellSchool`:
```C#
[AllowedOn(typeof(BlueprintBuff)), false)]
```
This has no effect on the code but it indicates which blueprints can make use of a given component type. If you add a component to an unlisted blueprint type it may work, but often it will never even be referenced. Unless you really need to, it's advisable to only use components inside of explicitly supported blueprint types.

If a component has no `AllowedOn` attribute it should work on any blueprint. Make sure you check the component's parent classes for attributes as well.

There is one other attribute that restricts component usage:
```C#
[AllowMultipleComponents]
```
By default a blueprint only supports a single instance of a component type. Components annotated with `AllowMultipleComponents` can be added as many times as needed.

## ElementsArray

TODO: Fill in