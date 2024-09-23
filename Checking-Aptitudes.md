To check the level of an aptitude is really simple, you need to get the `AptitudeCapability` and then check the aptitude you wanna get the level for.<br>
But what this means in code, let's check the next example:
```
const $AptitudeCapability = Java.loadClass('com.seniors.justlevelingfork.common.capability.AptitudeCapability');

ItemEvents.rightClicked(e => {
    const player = e.player;

    // First we need to get the aptitude capability of the player.
    const capability = $AptitudeCapability.get(player);
    // Then we can get the required level of the aptitude we're searching for.
    const strengthLevel = capability.getAptitudeLevel("strength");
})
```
Simple as that we can get the aptitude level of a player.
<br><br>
For any questions feel free to join my [discord](https://discord.com/invite/6c6cDU2mKj) and ask there.