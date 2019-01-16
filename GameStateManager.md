A GameStateManager(GSM) is similar to Android Activities in nature. Each State in a game has to be passed to `set` function of GSM to load the state.

GSM comprises of the following methods: `push`, `pop`, `set`, `update`, `render`

To load a state into GSM, say LevelState (assuming it exists already),
do
```
...
// gsm = new GameStateManager();
gsm.set(new LevelState(gsm,cam,viewport,stage))
```
or
```
gsm.push(new LevelState(gsm,cam,viewport,stage))
```

They key difference between `push` and `set` is that `push` pushes a state into the stack whereas `set` pops the previous state and then pushes the passed state. 