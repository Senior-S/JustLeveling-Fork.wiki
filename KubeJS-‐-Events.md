## KubeJS Events
JLFork adds new KubeJS events, you can find more info here:

- [`JLForkEvents.aptitudeLevelUp`](https://github.com/Senior-S/JustLeveling-Fork/blob/master/src/main/java/com/seniors/justlevelingfork/kubejs/events/LevelUpEvent.java)
- **JLForkEvents.skillToggled**

### JLForkEvents.skillToggled parameters
- `event.player`: ServerPlayer whose skill changed.
- `event.skill`: Skill instance. Use skill.name for its path.
- `event.enabled`: Resulting toggle states