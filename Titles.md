This page is a overview of the file located at `config/JLFork/justleveling-fork.titles.json5`<br>
*This file isn't automatically synchronized with the client so if you're hosting a server you need to manually give this file in the modpack folder to avoid issues!*

If you have any error check logs, each possible error message is explained in the [**Errors**](https://github.com/Senior-S/JustLeveling-Fork/wiki/Titles#Errors) section.

## Conditions
The conditions, as the name implies, are the conditions required to unlock that title.

Conditions follows the next format:<br>
`type/variable/comparator/value`

So lets explain each part of the format and it's possible values:

### Types: (The types are case sensitive, so keep the [CamelCase](https://en.wikipedia.org/wiki/Camel_case) format.)
* Aptitude (Requires the aptitude to match [`value`](https://github.com/Senior-S/JustLeveling-Fork/wiki/Titles#Value) and [`comparator`](https://github.com/Senior-S/JustLeveling-Fork/wiki/Titles#Comparators))
* Stat (Requires the stat to match [`value`](https://github.com/Senior-S/JustLeveling-Fork/wiki/Titles#Value) and [`comparator`](https://github.com/Senior-S/JustLeveling-Fork/wiki/Titles#Comparators))
* EntityKilled (Requires the kill of a specific entity)
* EntityKilledBy 
* Special (Only used for dimensions at the moment)
* BlockMined (Requires the stat to match [`value`](https://github.com/Senior-S/JustLeveling-Fork/wiki/Titles#Value) and [`comparator`](https://github.com/Senior-S/JustLeveling-Fork/wiki/Titles#Comparators))
* ItemCrafted (Requires the stat to match [`value`](https://github.com/Senior-S/JustLeveling-Fork/wiki/Titles#Value) and [`comparator`](https://github.com/Senior-S/JustLeveling-Fork/wiki/Titles#Comparators))
* ItemUsed (Requires the stat to match [`value`](https://github.com/Senior-S/JustLeveling-Fork/wiki/Titles#Value) and [`comparator`](https://github.com/Senior-S/JustLeveling-Fork/wiki/Titles#Comparators))
* ItemBroken (Requires the stat to match [`value`](https://github.com/Senior-S/JustLeveling-Fork/wiki/Titles#Value) and [`comparator`](https://github.com/Senior-S/JustLeveling-Fork/wiki/Titles#Comparators))
* ItemPickedUp (Requires the stat to match [`value`](https://github.com/Senior-S/JustLeveling-Fork/wiki/Titles#Value) and [`comparator`](https://github.com/Senior-S/JustLeveling-Fork/wiki/Titles#Comparators))
* ItemDropped (Requires the stat to match [`value`](https://github.com/Senior-S/JustLeveling-Fork/wiki/Titles#Value) and [`comparator`](https://github.com/Senior-S/JustLeveling-Fork/wiki/Titles#Comparators))
* Advancement (Requires the stat to match [`value`](https://github.com/Senior-S/JustLeveling-Fork/wiki/Titles#Value) and [`comparator`](https://github.com/Senior-S/JustLeveling-Fork/wiki/Titles#Comparators)) (If the advancement have a `/` it should be replaced with a `-`)

### Variable:
* Aptitude name
* Stat name (Namespace isn't required)
* Entity name (Namespace required)
* Dimension name (Namespace required)

### Comparators:
* equals
* greater 
* less
* greater_or_equal
* less_or_equal

### Value:
This part of the format only accept numbers, the unique exception is the *Special* type which requires a text.

## Adding a new title
If you wanna add a new title you will require first some basic understanding of the [**conditions**](https://github.com/Senior-S/JustLeveling-Fork/wiki/Titles#Conditions).

To add a new title you only need to add a new object into the `titleList`.<br>
In this example I'll create the title **God**, it will require to have all aptitudes to level 32.<br>
First let's paste a new object into the title list:
```json5
{
	// Titles list
	titleList: [
		{
			title_id: "rookie",
			conditions: [],
			default: true
		},
		{
			title_id: "god", // Define an ID for the title, this ID can't have spaces and will be only a internal id.
			conditions: [
				"aptitude/Strength/greater_or_equal/32",
				"aptitude/Constitution/greater_or_equal/32",
				"aptitude/Dexterity/greater_or_equal/32",
				"aptitude/Defense/greater_or_equal/32",
				"aptitude/Intelligence/greater_or_equal/32",
				"aptitude/Building/greater_or_equal/32",
				"aptitude/Magic/greater_or_equal/32",
				"aptitude/Luck/greater_or_equal/32",
			],
			default: false // Should your title be given to players by default? Usually if it have conditions you will want to set this option to false
		}
	]
}
```
![image](https://github.com/user-attachments/assets/5e3d2284-337d-4a03-91dc-0c3f9e0b8c5d)<br>
Ok so, we added a new title, but it game it looks like this, why? Well, when adding a new title you will need to add their respective translations too.

This is a simple step but you require to already have a resource pack, if you don't have one check [**this page**](https://github.com/Senior-S/JustLeveling-Fork/wiki/Resource-pack-support).

In this case we need to add the title name and the description, for that we need to edit the lang file. (`lang/en_us.json` in this case)<br>
*You can see the other titles translations in lines 260-300 and their descriptions in lines 302-343.*<br>

We need to add 2 new lines to this file so lets do it, it should look something like this:
![image](https://github.com/user-attachments/assets/b5f45135-87e1-4d0c-85a3-4323913937a0)<br>
I added this lines at the end of the file but you can add the lines anywhere on the file.

After adding the lines to the file and applying the resource pack, if you have done everything fine, the title will look like this:<br>
![image](https://github.com/user-attachments/assets/f75c3164-c397-456d-9fec-eb2fb09478b1)

## Errors
If you have any error while adding your title the error will be logged into the console.<br>
Here I'll explain all the meaning of the possible errors.

As an example a general error will be logged like this:<br>
`>> Error! Title rookie have a wrong formatted condition. (General)`

*General:* The condition can't be split in 4 four exact parts.

*Condition type:* The condition doesn't exists.

*Comparator:* The comparator doesn't exists.

*Value:* The value isn't a number or can't be parsed to a integer.

*Aptitude name:* The aptitude name doesn't exists.

*Stat name:* The defined stat doesn't exists.

And that's it! Feel free to join the [discord](https://discord.com/invite/6c6cDU2mKj) if you have any issue and post it on the issues forum so I can personally help you ^^
