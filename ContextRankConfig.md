# WIP

**Last Updated For Game Version: 1.0.6**

* **Code**:
    * `Kingmaker.UnitLogic.Mechanics.Components.ContextRankConfig`
    * `Kingmaker.UnitLogic.Mechanics.ContextValue`
* **Supported Blueprints**:
    * `BlueprintAbility`
    * `BlueprintAbilityAreaEffect`
    * `BlueprintBuff`
    * `BlueprintFeature`
    * `BlueprintItemEnchantment`

`ContextRankConfig` is used to define dynamic numerical values for use in other components. There are three primary fields used to configure them:

```C#
public AbilityRankType m_Type;

public ContextRankBaseValueType m_BaseValueType;

public ContextRankProgression m_Progression;
```

#### AbilityRankType

If you look through the existing blueprints, you'll notice lots of abilities and features have multiple `ContextRankConfig` components. `AbilityRankType` is an enum used in `ContextValue` to reference a specific `ContextRankConfig`:

```C#
var components = new List<BlueprintComponent>();
components.Add(
  new ContextRankConfig {
    m_Type = AbilityRankType.DamageDice,
    m_BaseValueType = ContextRankBaseValueType.CharacterLevel
  });
var damageDice =
  new ContextValue {
    ValueType = ContextValueType.Rank,
    ValueRank = AbilityRankType.DamageDice
  };

components.Add(
  new ContextRankConfig {
    m_Type = AbilityRankType.StatBonus,
    m_BaseValueType = ContextRankBaseValueType.BaseAttack)
var statBonus =
  new ContextValue {
    ValueType = ContextValueType.Rank,
    ValueRank = AbilityRankType.StatBonus
  };

components.Add(
  new BuffAllSkillsBonus {
    Value = 1,
    Multiplier = damageDice
  });
components.Add(
  new SpellPenetrationBonus {
    Value = statBonus
  });
```

If you add these components to a buff, then while it is active the unit will add their character level to all skill checks and their base attack bonus to all spell penetration checks.

Notice that the names of the rank type, `DamageDice` and `StatBonus` are meaningless. The only thing that is important is that the `ContextValue` and `ContextRankConfig` reference the same type. You cannot use multiple `ContextRankConfig` components with the same rank type; one will overwrite the other.