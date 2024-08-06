JL Have 8 predefined aptitudes that the player can level up to unlock the use of items.

The 8 predefined aptitudes are:
* [Strength](https://github.com/Senior-S/JustLeveling-Fork/wiki/Strength)
* [Dexterity](https://github.com/Senior-S/JustLeveling-Fork/wiki/Dexterity)
* [Intelligence](https://github.com/Senior-S/JustLeveling-Fork/wiki/Intelligence)
* [Magic](https://github.com/Senior-S/JustLeveling-Fork/wiki/Magic)
* [Constitution](https://github.com/Senior-S/JustLeveling-Fork/wiki/Constitution)
* [Defense](https://github.com/Senior-S/JustLeveling-Fork/wiki/Defense)
* [Building](https://github.com/Senior-S/JustLeveling-Fork/wiki/Building)
* [Luck](https://github.com/Senior-S/JustLeveling-Fork/wiki/Luck)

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