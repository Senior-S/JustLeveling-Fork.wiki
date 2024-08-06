JL Have 8 predefined aptitudes that the player can level up to unlock the use of items.

The 8 predefined aptitudes are:
* Strength
* Dexterity
* Intelligence
* Magic
* Constitution
* Defense
* Building
* Luck

You can define what items are blocked in their respective configuration file.
To add new blocked items you can follow the next format:
```
{
  item: "minecraft:diamond",
  aptitudes: [
    {
      aptitude: "Strength",
      level: 2,
    }
  ]
}
```
A item can have multiple aptitudes as a requirement.