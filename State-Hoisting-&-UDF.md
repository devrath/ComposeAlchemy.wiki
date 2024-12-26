<div align="center">

| `𝙲𝙾𝙽𝚃𝙴𝙽𝚃𝚂` |
| ---------- |
| [`Stateful & Stateless Composables`](https://github.com/devrath/ComposeAlchemy/wiki/State-Hoisting-&-UDF#stateful--stateless-composables) |
| [`Why prefer Stateless Composables`]() |


</div>

## Stateful & Stateless Composables
#### `Stateful Composable`
* It is a composable that contains a state.
* Even if a reference in the composable changes the state or modifies the appearance if that state is not maintained within the confined boundaries of the composable, it is not stateful composable.
* The only advantage of a stateful composable is that we need to use a composable that comes with all the functionalities of the composable functionality.
* But we should always try to avoid the stateful composable.

#### `Stateless Composable`
* If the composable does not contain the state within the confined boundaries of the composable, Then it is called stateless composable.

## Why prefer Stateless Composables