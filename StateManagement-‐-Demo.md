<div align="center">

| `𝙲𝙾𝙽𝚃𝙴𝙽𝚃𝚂` |
| ---------- |
| [`How to manage the states`](https://github.com/devrath/ComposeAlchemy/wiki/StateManagement-%E2%80%90-Demo#how-to-manage-the-states) |
| [`How to have the states in view-model`](https://github.com/devrath/ComposeAlchemy/wiki/StateManagement-%E2%80%90-Demo#how-to-have-the-states-in-view-model) |
| [`Getting a reference of view-model in compose the vanilla way`](https://github.com/devrath/ComposeAlchemy/wiki/StateManagement-%E2%80%90-Demo#getting-a-reference-of-view-model-in-compose-the-vanilla-way) |
| [`Observing the state in the compose UI from view-model`](https://github.com/devrath/ComposeAlchemy/wiki/StateManagement-%E2%80%90-Demo#observing-the-state-in-the-compose-ui-from-view-model) |
| [`Properly setting the Preview and Route for observing ViewModel state`](https://github.com/devrath/ComposeAlchemy/wiki/StateManagement-%E2%80%90-Demo#properly-setting-the-preview-and-route-for-observing-viewmodel-state) |

</div>



### `How to manage the states`
* Components 
  * `UI` -----------> Reacts to the state changes.
  * `data-calss` ---> Holds the state.
  * `view-model` ---> Manages the state of the UI and stores the state.
* By doing above, We keep the UI as pure as possible.
* We can also keep the state at a single place and modify it and alter it and if any bugs 🐞 arise we can identify it easily in one place.


### `How to have the states in view-model`

#### `Method -1`
``` kotlin
class NumberGuessViewModel : ViewModel() {
    var state by mutableStateOf(NumberGuessState())
        private set
}
```

* Please look at keeping the data class in a mutable state. 
* We have only a private setter method.
* This way we can modify the state only from inside the view model and observe the state from outside the view model.

#### `Method -2`
``` kotlin
class NumberGuessViewModel : ViewModel() {
    private val _state = MutableStateFlow(NumberGuessState())
    val state = _state.asStateFlow()
}
```

* Observe here we have a private value of a mutable state flow that can only be modified from inside the view model.
* A public flow is exposed that can be observed from outside.

### `Getting a reference of view-model in compose the vanilla way`

**View-Model**
```kotlin
class NumberGuessViewModel : ViewModel() {
    private val _state = MutableStateFlow(NumberGuessState())
    val state = _state.asStateFlow()
}
```

**UI**
```kotlin
@Composable
fun NumberGuessDemoScreen(modifier: Modifier = Modifier) {
    val viewModel = viewModel<NumberGuessViewModel>()
}
```


### `Observing the state in the compose UI from view-model`

**Dependencies**
```kotlin
implementation("androidx.lifecycle:lifecycle-runtime-compose:2.8.7")
implementation("androidx.lifecycle:lifecycle-viewmodel-compose:2.8.7")
```

* We should always use `collectAsStateWithLifecycle` because the flow is collected with awareness of `fragment`, and `activity` lifecycles.
* Also it makes sure the the flow is not active when the app is not active in the foreground and is in the background.

```kotlin
@Composable
fun NumberGuessDemoScreen(modifier: Modifier = Modifier) {
    val viewModel = viewModel<NumberGuessViewModel>()
    val state by viewModel.state.collectAsStateWithLifecycle()
}
```

### `Properly setting the Preview and Route for observing ViewModel state`



