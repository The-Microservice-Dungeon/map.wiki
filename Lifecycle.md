# Lifecycle

## Create a new Gameworld
![](https://github.com/The-Microservice-Dungeon/map/raw/main/docs/gameworld-creation.png)

The entrypoint to our service is the creation of a new Gameworld.

You can create a new Gameworld by calling the [`POST /gameworlds`](https://the-microservice-dungeon.github.io/docs/openapi/map#tag/gameworlds/paths/~1gameworlds/post) endpoint.

This will call the `GameworldBuilder.create_regular_gameworld` method which will initialize the Gameworld, and build all `Planets/Spacestations`.

We build the planets in Memory with Hash datastructures first, and finally call the `update_all` method to insert the Gameworld, including the Planets, into the database in a single SQL query.

As soon as the Gameworld is created, we return the json payload to the caller of the POST request.
All other Gameworlds statuses are set to `"inactive"`

There are several things happening asynchronously after the Gameworld is created:
- Initialize Resources in a background worker
  - Depending on the size of a Gameworld creating every part of it synchronously could potentially block other processes, that's why the creation of resources is handled by a background worker.
- Send out `"gameworld-created"` event
- Send out `"spacestation-created"` events

## Create a new Mining
![](https://github.com/The-Microservice-Dungeon/map/raw/main/docs/mining-creation.png)

You can create a new Mining by calling the [`POST /planets/:planet_id/mining`](https://the-microservice-dungeon.github.io/docs/openapi/map#tag/gameworlds/paths/~minings/post) endpoint.

## Create a new Replenishment
![](https://github.com/The-Microservice-Dungeon/map/raw/main/docs/replenishment-creation.png)

## Create a new Exploration
![](https://github.com/The-Microservice-Dungeon/map/raw/main/docs/exploration-creation.png)