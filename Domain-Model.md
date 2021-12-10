![](https://github.com/The-Microservice-Dungeon/map/raw/4ceb92b4bff2c108626bdacec99dc6d945e10212/docs/domain-model.png)

*All of our models have an `id`, `created_at` and `updated_at` field.*

# Main Domain Model

## Gameworlds

A Gameworld serves as a container structure for all planets. 
Besides the main fields it also includes the following fields:

```ruby
status: "active" || "inactive"
name: :string
```

## Planets

A Planet belongs to a Gameworld. Internally we use the `x` and `y` field to keep our Gameworld generation simple.
The `x` and `y` fields are not exposed in the json views.

A planet can be soft deleted by setting the `deleted_at` field, to make it non enterable.

Neighbouring planets are lazily fetched with a simple SQL query, optimized with the proper x and y indexes:

```ruby
Planet.where(x: (x - 1), y: y)
      .or(Planet.where(x: (x + 1), y: y))
      .or(Planet.where(x: x, y: (y - 1)))
      .or(Planet.where(x: x, y: (y + 1)))
      .where(gameworld_id: gameworld_id, deleted_at: nil)
```

Besides the main fields it also includes the following fields:

```ruby
gameworld_id: :uuid
planet_type: "default" || "spacestation"
x: :integer
y: :integer
movement_difficulty: :integer
recharge_multiplicator: :integer
deleted_at: :datetime
```

## Resources

A Resource belongs to a Planet.

Besides the main fields it also includes the following fields:

```ruby
planet_id: :uuid
resource_type: "coal" || "iron" || "gem" || "gold" || "platin"
max_amount: :integer
current_amount: :integer
```

# Event Domain Model

The Event Domain Models do have additional fields to properly represent the Kafka Header and Payload: `optional: transaction_id` and `version`. Each of those Models do also implement a `publish_*_event` method, which is called on the `after_create` callback.

## Minings

Whenever a mining is created it triggers side effects on the referenced resource. It subtracts the `amount_requested` from the resource's `current_amount`.

## Replenishments

Whenever a mining is created it triggers side effects on the referenced resource. It sets the resource's `current_amount` to the resource's `max_amount`

## Explorations

`TODO: Is this needed anymore?`

An exploration publishes the information of a planet via the `planet-explored` event.