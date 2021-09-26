**Last Updated For Game Version: 1.0.6**

# Prerequisites

* **Code**: `Kingmaker.Blueprints.Classes.Prerequisites`
* **Supported Blueprints**:
    * `BlueprintArchetype`
    * `BlueprintCharacterClass`
    * `BlueprintFeature`

Prerequisites are a subset of blueprint components with requirements that must be satisfied before a character can select a feature, class, or archetype.

All prerequisites are prefixed with _Prerequisite_ and inherit from the `Prerequisite` class. The `Prerequisite` class defines three common fields and an associated enum:

```C#
Prerequisite.GroupType Group;
bool CheckInProgression;
bool HideInUI;

enum GroupType
{
  All,
  Any,
  ForcedTrue
}
```

