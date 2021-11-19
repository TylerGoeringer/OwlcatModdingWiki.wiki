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
   "$type": "AbilityCustomMeleeAttack",
   "m_Type": "DevastatingBlow"
  }
]
```

When the ability is activated, the `AbilityCustomMeleeAttack` is triggered.

### Types

**Important: There are 3 major types of ability effects and only the first of each will trigger when an ability is activated. The Miss Effect, `AbilityEffectMiss` is an exception to this rule, discussed below.**

1. Deliver Effects: `Kingmaker.UnitLogic.Abilities.Components.Base.AbilityDeliverEffect`
    * These determine which targets are affected by the Apply Effect or Miss Effect.
    * These may _also_ trigger effects of their own, e.g. `AbilityDeliverAttackWithWeapon`
    * To identify how it interacts with Apply Effect and Miss Effect, you'll need to look at its implementation of `Deliver()`:
        * If it sets `AttackRoll` on the returned `AbilityDeliveryTarget, the Apply Effect only applies on a hit and the Miss Effect only applies on a miss.
![AbilityDeliveredByWeapon setting AttackRoll](https://raw.githubusercontent.com/TylerGoeringer/OwlcatModdingWiki/main/Media/WrathStructure/Abilities/deliver_effect_attack_roll.PNG)
        * Otherwise the Apply Effect is always applied and the Miss Effect is never applied. However, some of these components, e.g. `AbilityDeliverChain`, will not return targets that were missed. This means the Apply Effect is only applied to hit targets and Miss Effect is never applied.
    * Breakdown of some basic Deliver Effects:

| Name                             | Effect                                | Apply Effect                  | Miss Effect    |
| -------------------------------- | --------------------------------------| :---------------------------: | :------------: |
| `AbilityDeliverAttackWithWeapon` | Attacks with main weapon              | All targets                   | No effect      |
| `AbilityDeliverChain`            | Launches a chain projectile           | Targets hit by the projectile | No effect      |
| `AbilityDeliverDelay`            | Waits before applying the effect      | All targets                   | Does not apply |
| `AbilityDeliveredByWeapon`       | Uses the last weapon attack roll made | Hit targets                   | Missed targets |
| `AbilityDeliverProjectile`       | Launches a projectile                 | Hit targets                   | Missed targets |
| `AbilityDeliverTouch`            | Makes a touch attack                  | Hit targets                   | Missed targets |

2. Apply Effect: `Kingmaker.UnitLogic.Abilities.Components.Base.AbilityApplyEffect`
    * Used to apply an effect to the targets.
    * `AbilityEffectRunAction` is a notable Apply Effect which can be used for triggering multiple effects.
3. Select Target: `Kingmaker.UnitLogic.Abilities.Components.Base.AbilitySelectTarget`
    * Enables area of effect targeting, e.g. `AbilityAffectLineOnGrid`

The major difference between using ability effects and actions is the way the context behaves. Ability effects will modify the `AbilityExecutionContext` which is referenced by other ability effects in the same ability. For example, an ability which triggers a melee weapon attack that deals damage on a miss the blueprint components might look like this:

```json
{
  {
    "$type": "AbilityExecuteActionOnCast",
    "Actions": {
      "Actions": [ { "$type": "ContextActionMeleeAttack" } ]
    }
  },
  { "$type": "AbilityDeliveredByWeapon" },
  { "$type": "AbilityEffectRunAction", "Actions": { "Actions": [] } },
  {
    "$type": "AbilityEffectMiss",
    "UseTargetSelector": true,
    "MissAction": {
      "Actions": [ { "$type": "ContextActionDealDamage" } ]
    }
  }
}
```

Breaking it down:

1. `AbilityExecuteActionOnCast` is a non-ability effect component that triggers a melee attack using `ContextActionMeleeAttack`.
2. `AbilityDeliveredByWeapon` is the first Deliver Effect. This is a special effect which takes the result of the last weapon attack and stores it in `AbilityExecutionContext` to determine whether the Apply Effect or Miss Effect triggers.
3. `AbilityEffectRunAction` is the first Apply Effect and will be triggered if the melee attack hits the target. Any actions that should trigger only on a hit go here.
3. `AbilityEffectMiss` is a special type of Apply Effect and will be triggered if the melee attack misses the target.

#### Effect Miss / AbilityEffectMiss

This should not be used as a normal Apply Effect. When an ability is used:

1. The first Deliver Effect is triggered using the first Select Target.
2. The `AbilityExecutionContext` is checked for the results of the last attack.
    * If there was no attack or it was a hit, the first Apply Effect is triggered.
    * If the last attack missed, the first Effect Miss component is triggered.

As a result, if `AbilityEffectMiss` is the first or only Apply Effect component it will be triggered regardless of whether the last attack hits or misses. You can see this logic in `AbilityExecutionProcess#ApplyEffect(AbilityExecutionContext, AbilityDeliveryTarget, AbilityApplyEffect, AbilitySelectTarget)`.

To use `AbilityEffectMiss` your ability must:

1. Use an appropriate Deliver Effect; it must populate `AbilityDeliveryTarget#AttackRoll`. Appropriate types:
    * `AbilityDeliveredByWeapon`
    * `AbilityDeliverClashingRocks`
    * `AbilityDeliverProjectile`
    * `AbilityDeliverTouch`
2. Include `AbilityEffectMiss` in the components array _after_ another Apply Effect. If it is the first effect, it will be applied every time regardless of the attack outcome.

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