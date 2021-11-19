**Last Updated For Game Version: 1.0.2**

An ability represents actions a character can take. This includes spells, combat maneuvers, and class abilities. This does not include basic character behavior like movement or basic weapon attacks. Every ability is either an `Ability` or `ActivatableAbility`.

# Ability

* **Blueprint**: `Kingmaker.UnitLogic.Abilities.Blueprints.BlueprintAbility`
* **Code**: `Kingmaker.UnitLogic.Abilities.Ability`

Most character actions are implemented as an Ability. These are usually triggered by selecting them on a unit's action bar.

Although the Ability class is the implementation, it mostly serves a proxy between the action bar and `Kingmaker.UnitLogic.Abilities.AbilityData`. When an ability is used in game `AbilityData#Cast(AbilityExecutionContext)` is called to execute the ability.

## Ability Effects

* **Code**: `Kingmaker.UnitLogic.Abilities.Components`

Ability effects are a class of `BlueprintComponent` that attach mechanical effects to an ability. As a simple example, here are the components used for Two-Handed Fighter Devastation Blow:

```json
"Components": [
 {
   "$type": "Kingmaker.UnitLogic.Abilities.Components.AbilityCustomMeleeAttack, Assembly-CSharp",
   "m_Type": "DevastatingBlow"
  }
]
```

When the ability is activated, the `AbilityCustomMeleeAttack` is triggered.

### Types

**Important: There are 3 major types of ability effects and only the first of each will trigger when an ability is activated. `AbilityEffectMiss` is an exception to this rule, discussed below.**

1. `Kingmaker.UnitLogic.Abilities.Components.Base.AbilityDeliverEffect`
    * Supports most attack effects, e.g. `AbilityDeliverAttackWithWeapon`
2. `Kingmaker.UnitLogic.Abilities.Components.Base.AbilityApplyEffect`
    * Enables things like applying buffs or state changes, e.g. `AbilityApplyFact`
    * Includes `AbilityEffectRunAction` which is useful for executing multiple actions than enabled through Ability Effects only
3. `Kingmaker.UnitLogic.Abilities.Components.Base.AbilitySelectTarget`
    * Enables targeting for AoE abilities, e.g. `AbilityAffectLineOnGrid`

The major difference between using ability effects and actions is the way the context behaves. Ability effects will modify the `AbilityExecutionContext` which is then referenced by other ability effects in the same ability. For example, an ability which triggers a melee weapon attack that deals damage on a miss the blueprint components might look like this:

```jsonc
{
  "$type": "Kingmaker.UnitLogic.Abilities.Components.AbilityExecuteActionOnCast, Assembly-CSharp",
  "Actions": {
    "$type": "Kingmaker.ElementsSystem.ActionList, Assembly-CSharp",
    "Actions": [
      {
        "$type": "Kingmaker.UnitLogic.Mechanics.Actions.ContextActionMeleeAttack, Assembly-CSharp"
      }
    ]
  }
},
{
  "$type": "Kingmaker.UnitLogic.Abilities.Components.AbilityDeliveredByWeapon, Assembly-CSharp"
},
{
  "$type": "Kingmaker.UnitLogic.Abilities.Components.AbilityEffectRunAction, Assembly-CSharp",
  "Actions": {
    "$type": "Kingmaker.ElementsSystem.ActionList, Assembly-CSharp",
    "Actions": []
  }
},
{
  "$type": "Kingmaker.UnitLogic.Abilities.Components.AbilityEffectMiss, Assembly-CSharp",
  "UseTargetSelector": true,
  "MissAction": {
    "$type": "Kingmaker.ElementsSystem.ActionList, Assembly-CSharp",
    "Actions": [
      {
        "$type": "Kingmaker.UnitLogic.Mechanics.Action.ContextActionDealDamage, Assembly-CSharp",
        // etc.
      }
    ]
  }
}
```

Breaking it down:

1. `AbilityExecuteActionOnCast` is a non-ability effect component that triggers a melee attack using `ContextActionMeleeAttack`.
2. `AbilityDeliveredByWeapon` is the first `AbilityDeliverEffect`. This is a special effect which will take the result of the last weapon attack and store it in `AbilityExecutionContext` which is used to determine whether to apply the first `AbilityApplyEffect` or the first `AbilityEffectMiss`.
3. `AbilityEffectRunAction` is the first `AbilityApplyEffect` and will be triggered if the melee attack hits the target. Any actions that should trigger only on a hit go here.
3. `AbilityEffectMiss` is a special type of `AbilityApplyEffect` and will be triggered if the melee attack misses the target.

#### AbilityEffectMiss

This should not be used as a normal `AbilityApplyEffect`. When an ability is used:

1. The first `AbilityDeliverEffect` is triggered using the first `AbilitySelectTarget`.
2. The `AbilityExecutionContext` is checked for the results of the last attack.
    * If there was no attack or it was a hit, the first `AbilityApplyEffect` component is triggered.
    * If the last attack missed, the first `AbilityEffectMiss` component is triggered.

As a result, if `AbilityEffectMiss` is the first or only `AbilityApplyEfect` component it will be triggered regardless of whether the last attack hits or misses. You can see this logic in `AbilityExecutionProcess#ApplyEffect(AbilityExecutionContext, AbilityDeliveryTarget, AbilityApplyEffect, AbilitySelectTarget)`.

To use `AbilityEffectMiss` your ability must:

1. Use an appropriate `AbilityDeliverEffect` component; it must set `AbilityDeliveryTarget#AttackRoll`. Appropriate types:
    * `AbilityDeliveredByWeapon`
    * `AbilityDeliverClashingRocks`
    * `AbilityDeliverProjectile`
    * `AbilityDeliverTouch`
2. Include `AbilityEffectMiss` in the components array _after_ another `AbilityApplyEffect`. If it is the first effect, it will be applied every time regardless of the attack outcome.

#### Other Types

* `AbilityExecuteActionOnCast` is not typed as an ability effect and can be used to trigger any arbitrary actions when the ability is used.
* `AbilityEffectRunActionOnClickedTarget` is the same as `AbilityExecuteActionOnCast` but does not support conditions.

## Additional Code Links

* `Kingmaker.Controllers.AbilityExecutionProcess` and `Kingmaker.Controllers.AbilityExecutionController`
    * Manage the process of casting an ability and applying its effects
    * See `AbilityExecutionProcess#ProcessRoutine()` for details on how ability effects are triggered

# Activatable Ability

* **Blueprint**: `Kingmaker.UnitLogic.Abilities.Blueprints.BlueprintActivatableAbility`
* **Code**: `Kingmaker.UnitLogic.ActivatableAbilities.ActivatableAbility`

Activatable abilities can be toggled on or off. Examples include [Aasimar's Light Halo](https://pathfinderwrathoftherighteous.wiki.fextralife.com/Light+Halo), [Hunter's Animal Focus](https://pathfinderwrathoftherighteous.wiki.fextralife.com/Animal+Focus), and [Barbian's Rage](https://pathfinderwrathoftherighteous.wiki.fextralife.com/Rage).

Most activatable abilities implement their functionality by applying a buff when activated and removing it when deactivated.