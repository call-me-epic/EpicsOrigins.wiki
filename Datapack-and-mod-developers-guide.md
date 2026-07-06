# Adding evolution:
Evolution mechanic is implemented to [origins upgrade](https://origins.readthedocs.io/en/latest/json/upgrade/) feature. All you must do is to add "epicsorigins:end/draconic_evolution" advancement as a condition to upgrade an origin.
```json
"upgrades": [
    {
        "condition": "epicsorigins:end/draconic_evolution",
        "origin": "origins_addon:custom_origin"
    }
]
```

# New power types usage:
### Look power:
Fields
| Field | Type | Default | Description |
|---|---|---|---|
|`model_type`|[Identifier](https://origins.readthedocs.io/en/latest/types/data_types/identifier/)|   |Identifier of the model type that will be used.|
|`texture_location`|[Identifier](https://origins.readthedocs.io/en/latest/types/data_types/identifier/)|   |Path to the location of your texture.|
|`should_render`|[Boolean](https://origins.readthedocs.io/en/latest/types/data_types/boolean/)|`true`|Determines should look be rendered by default.|
|`key`|[Key](https://origins.readthedocs.io/en/latest/types/data_types/key/)|`{"key": "key.epicsorigins.change_look"}`|Which active key this power should respond to.|

Example:
```json
{
    "type": "epicsorigins:player_look",
    "texture_location": "epicsorigins:textures/entity/player/custom_ears.png",
    "model_type": "epicsorigins:look/fox_ears"
}
```

All basic model types:
- "epicsorigins:look/fox_ears"
- "epicsorigins:look/fox_tail"
- "epicsorigins:look/demon_horns"
- "epicsorigins:look/demon_tail"
- "epicsorigins:look/mermaid_tail"
- "epicsorigins:look/wings"

### Entity transformation power:
Fields
| Field | Type | Default | Description |
|---|---|---|---|
|`active_by_default`|[Boolean](https://origins.readthedocs.io/en/latest/types/data_types/boolean/)|`false`|Determines should the power be active by default.|
|`changeable`|[Boolean](https://origins.readthedocs.io/en/latest/types/data_types/boolean/)|`true`|Determines should the power be toggleable or not.|
|`entity_type`|[Identifier](https://origins.readthedocs.io/en/latest/types/data_types/identifier/)|   |Entity type that player will transform to.|
|`key`|[Key](https://origins.readthedocs.io/en/latest/types/data_types/key/)|`{"key": "key.origins.primary_active"}`|Which active key this power should respond to.|

Example:
```json
{
    "type": "epicsorigins:entity_transformation",
    "entity_type": "minecraft:zombie",
    "active_by_default": true
}
```

### Over time resource power:
Fields
| Field | Type | Default | Description |
|---|---|---|---|
|`min`|[Integer](https://origins.readthedocs.io/en/latest/types/data_types/integer/)| |The minimum value of the resource.|
|`max`|[Integer](https://origins.readthedocs.io/en/latest/types/data_types/integer/)| |The maximum value of the resource.|
|`start_value`|[Integer](https://origins.readthedocs.io/en/latest/types/data_types/integer/)| _optional_ |The value of the resource when the entity first receives the power. If not set, this will be set to the value of the `min` integer field.|
|`decrement_speed`|[Integer](https://origins.readthedocs.io/en/latest/types/data_types/integer/)| `1` |The amount by which the value of the resource will decrease with each tick. If not set, this will be set to the value of the `decrement_speed` integer field.|
|`increment_speed`|[Integer](https://origins.readthedocs.io/en/latest/types/data_types/integer/)| _optional_ |The amount by which the value of the resource will increase with each tick.|
|`hud_render`|[Hud Render](https://origins.readthedocs.io/en/latest/types/data_types/hud_render/)| _optional_ |Determines how the resource is visualized on the HUD.|
|`min_action`|[Entity Action Type](https://origins.readthedocs.io/en/latest/types/entity_action_types/)| _optional_ |If specified, this action will be executed on the entity whenever the minimum value is reached.|
|`max_action`|[Entity Action Type](https://origins.readthedocs.io/en/latest/types/entity_action_types/)| _optional_ |If specified, this action will be executed on the entity whenever the maximum value is reached.|
|`lost_action`|[Entity Action Type](https://origins.readthedocs.io/en/latest/types/entity_action_types/)| _optional_ |If specified, this action will be executed on the entity whenever the power gets lost or the entity gets killed.|
|`gain_action`|[Entity Action Type](https://origins.readthedocs.io/en/latest/types/entity_action_types/)| _optional_ |If specified, this action will be executed on the entity whenever the power gets gained or the entity gets respawned.|

Example:
```json
{
  "type": "epicsorigins:over_time_resource",
  "max_action": {
    "type": "origins:set_on_fire",
    "duration": 5
  },
  "min_action": {
    "type": "origins:extinguish"
  },
  "condition": {
    "type": "origins:sprinting"
  },
  "min": 0,
  "max": 20,
  "start_value": 20,
  "decrement_speed": 2,
  "increment_speed": 1,
  "hud_render": {
    "should_render": false
  }
}
```

### Wolf fear power:
If the entity has this power wolves will always attack you.

Fields

_None._

Example:
```json
{
  "type": "epicsorigins:wolf_fear"
}
```

### Slime movement power:
If the entity has this power it will bounce from blocks and water like a slime.

Fields

_None._

Example:
```json
{
  "type": "epicsorigins:slime_movement"
}
```

### Size power:
Fields
| Field | Type | Default | Description |
|---|---|---|---|
|`size`|[Float](https://origins.readthedocs.io/en/latest/types/data_types/float/)|`1.0`|Size multiplier for hitbox and model.|
|`width`|[Float](https://origins.readthedocs.io/en/latest/types/data_types/float/)|`0.0`|If value is higher than 0 it replaces base hitbox width.|
|`height`|[Float](https://origins.readthedocs.io/en/latest/types/data_types/float/)|`0.0`|If value is higher than 0 it replaces base hitbox height.|

Example:
```json
{
    "type": "epicsorigins:size",
    "size": 0.5
}
```

# New entity action types usage:

### Grant ability action:
Fields
| Field | Type | Default | Description |
|---|---|---|---|
|`ability`|[Identifier](https://origins.readthedocs.io/en/latest/types/data_types/identifier/)| |The namespace and ID of the [Player ability](https://origins.readthedocs.io/en/latest/types/data_types/player_ability/) to be granted to the entity.|
|`source`|[Identifier](https://origins.readthedocs.io/en/latest/types/data_types/identifier/)| |The namespace and ID of the source of the power which grants the ability.|

Example:
```json
{
  "type": "epicsorigins:grant_ability",
  "ability": "minecraft:invulnerable",
  "source": "origins_addon:custom_origin"
}
```

### Revoke ability action:
Fields
| Field | Type | Default | Description |
|---|---|---|---|
|`ability`|[Identifier](https://origins.readthedocs.io/en/latest/types/data_types/identifier/)| |The namespace and ID of the [Player ability](https://origins.readthedocs.io/en/latest/types/data_types/player_ability/) to be revoked from the entity.|
|`source`|[Identifier](https://origins.readthedocs.io/en/latest/types/data_types/identifier/)| |The namespace and ID of the source of the power which revokes the ability.|

Example:
```json
{
  "type": "epicsorigins:revoke_ability",
  "ability": "minecraft:invulnerable",
  "source": "origins_addon:custom_origin"
}
```

# Creating additional models

To create a new model you must create your own java class that extends `PlayerLookModelManager` interface of the addon.
```java
public class CustomModelManager implements PlayerLookModelManager {
    @override
    public void setAngles(LivingEntity entity, float limbAngle, float limbDistance, float animationProgress, float headYaw, float headPitch, PlayerLookModel<?> model) {
    }

    @override
    public boolean onRender(Pair<Identifier, List<String>> modelType, LivingEntity entity, PlayerLookModel<?> model) {
        return true;
    }

    @override
    public void addTexturedModelData(ModelData modelData) {
    }

    @override
    public void setVisible(boolean visible, PlayerLookModel<?> model) {
    }
}
```

In the `addTexturedModelData` method you can use addon's ModelPartData and add your custom model part to it.

In the `setVisible` method you must put visibility change functions of your custom model.

In the `setAngles` method you can create animations for your custom parts.

In the `onRender` method you can do changes in the model right before the rendering and return should the model part be rendered or not.

After that you must register your model manager using `PlayerLookModelManagerRegistry`. Write this in the `onInitializeClient()` method of your mod.

```java
public class YourModClient implements ClientModInitializer {
    @Override
    public void onInitializeClient() {
        PlayerLookModelManagerRegistry.register(new CustomModelManager())
    }
}
```

Now your model is added to the game, but to use it in datapacks we need to register your model type which will show your model using `ModelTypes` util. Write this in the `onInitialize()` method of your mod.

```java
public class YourMod implements ModInitializer {
    @Override
    public void onInitialize() {
        ModelTypes.register("look/your_identifier", List.of("first_part", "second_part", "custom_model_part"))
    }
}
```

First string is the identifier of your model type (it will be used in the look power in the `model type` field as "epicsorigins:look/your_identifier").
The second argument is the list path to the ModelPart which will be shown on the player if he has the power.