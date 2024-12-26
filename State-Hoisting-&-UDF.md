<div align="center">

| `𝙲𝙾𝙽𝚃𝙴𝙽𝚃𝚂` |
| ---------- |
| [`Stateful & Stateless Composables`](https://github.com/devrath/ComposeAlchemy/wiki/State-Hoisting-&-UDF#stateful--stateless-composables) |
| [`Why prefer Stateless Composables`](https://github.com/devrath/ComposeAlchemy/wiki/State-Hoisting-&-UDF#why-prefer-stateless-composables) |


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
* We should not completely go for stateless but we need to pass the state into the composable from outside so that the state is not completely managed inside of the composable.
* Say we have a counter composable that encloses the state of the counter within the composable.
* Now say we use the counter composable in our screen and extend its functionality by resetting the composable.
* This is 🚫 not possible because since we cannot access the state of the composable outside the composable, There is no way to reset it.
* `Solution`: We need to lift the state outside the composable and alter it outside if needed and when required by passing the state to it.
* This provides better usability of the composables.