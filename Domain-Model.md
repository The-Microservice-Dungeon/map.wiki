![](https://github.com/The-Microservice-Dungeon/map/raw/4ceb92b4bff2c108626bdacec99dc6d945e10212/docs/domain-model.png)

# Main Domain Model

*All of our models have an `id`, `created_at` and `updated_at` field.*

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

Neighbouring planets are lazily fetched with a simple SQL query:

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
planet: :uuid
resource_type: "coal" || "iron" || "gem" || "gold" || "platin"
max_amount: :integer
current_amount: :integer
```