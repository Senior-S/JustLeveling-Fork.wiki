This feature is only available from 1.0.1!

# What's a skill?
Skill can have multiple levels and it let's you implement your custom logic.
As an example you can have a skill that while enabled, let's you block an attack.

# Adding the skill.
**The skill must be registered in a startup script!**
<br>
First we need to import the required class, you can do that using the next line:
```
const $Skill = Java.loadClass('com.seniors.justlevelingfork.registry.skills.Skill')
```
With the class loaded, now we can hook to the register event of passives and add our own passive.
```
StartupEvents.registry('justlevelingfork:skills', event => {
    event.createCustom('skill_1', () => {
        return $Skill.add("skill_1", "Strength", 5, "textures/skill/strength/skill_1.png")
})
```
Let's explain a bit of the `$Skill.add` function, the function internally looks like this:<br>
`Skill add(String skillName, String aptitudeName, int levelRequirement, String texture)`<br>
So, having the internal arguments name, we can easily understand what we have done in the registry hook.<br>
- "skill_1" ~ Skill name, it can't have spaces and it must be lowercase
- "Strength" ~ Aptitude name, this is in what aptitude this skill will be. [Check all the original aptitudes here.](https://github.com/Senior-S/JustLeveling-Fork/wiki/Aptitudes)
- 5 ~ Required level to unlock the skill.
- "textures/skill/strength/skill_1.png" ~ Texture, the texture should be added using a resource pack. [Find the template for this here.](https://github.com/Senior-S/JustLeveling-Fork/wiki/Resource-pack-support)

Once the skill is added now we can start working on our own functions for the skill.<br>
The next part can be done in a server or client script with no problems.
<br>
First we need to be able to check if the player have the required skill enabled, to do that you need to load the `RegistrySkills` class.<br>
`const $RegistrySkills = Java.loadClass('com.seniors.justlevelingfork.registry.RegistrySkills')`<br>
Now we can now use the `isEnabled(Player player)` function to verify if the user have the skill enabled.<br>
For this example I'll send the player a message if they right click while having the skill enabled.
```
ItemEvents.rightClicked(e => {
    const player = e.player;

    const skill = $RegistrySkills.getSkill("skill_1");
    if(skill.isEnabled(player)){
        e.server.tell('Skill is enabled');
    }
})
```
As you can see first we need to get the skill using `$RegistrySkills.getSkill(String skill name)`, it's pretty self explanatory so I won't explain more about this function.
We have the skill, now what? Well, as you can see in the example, now we can just use `skill.isEnabled(player)`, if the player have the skill enabled we can integrate our own logic.
<br><br>

And simple as that we have our own skill added into JLFork!<br>
For any questions, feel free to join my [discord](https://discord.com/invite/6c6cDU2mKj) and ask there.