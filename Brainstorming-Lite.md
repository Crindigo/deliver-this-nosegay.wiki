One town. Random set of locations for different resources. Resources in locations have a minimum level required to gather. Locations can also have level ranges. Pick a location at random, start harvesting. At carrying capacity, go back to town and sell resources.

Each resource type has a character level instead of just one LV property. Gathering each type of resource adds EXP to that level type. Monsters/beasts are resource types. You kill them and get loot.

Quests will always be to gather resources/kill stuff. A quest will be picked at random for a resource that your character can acquire. Then you will go to a random location which has that resource.

Locations:

- Mines
- Lakes
- Forests
- Dungeons
- Plains
- Mountains
- Town (gather random shit)
- The higher your carry capacity, the farther out you can go

```json
{
  "resources": {
    "limonite": {
      "name": "hunk of %s",
      "msg": "harvesting a chunk of ferrous rock",
      "level": 1
    }
  }
}
```

# Acts?

Since this is an _open world adventure_, the story is freeform! Instead you are just grinding out gold for a list of stuff to buy. Either that, or make an upgrade system which can be automatic or manual.

- 100G: stick of gum
- 200G: shirt button
- 400G: tattered glove
- 700G: shampoo sample
- 1100G: corn flakes
- 1600G: 2016 playboy calendar
- 2200G: cheap screwdriver
- 2900G
- 3700G
- 4600G
- 5600G
- etc

# Stats

Stat growth will be weighted random based on the initial chosen stats so they all keep similar ratios. The speed multiplier will probably be logarithmic, so the bonus slows down as level-ups slow down.

- STR: hunting, gathering speed
- END: mining speed, carry capacity
- INT: cooking, science speed
- DEX: crafting, fishing speed
- CHA: sell price modifier

# Skills

Cooking: make random recipes, sell them

Crafting: craft random unique items, sell them

Fishing: get fish, sell them

Gathering: gather random stuff, sell them

Hunting: kill things, sell drops

Mining: mine minerals/ores/gems, sell them

Science: invent random things, sell patents. take stuff from Gathering drop list and add random prefixes?
