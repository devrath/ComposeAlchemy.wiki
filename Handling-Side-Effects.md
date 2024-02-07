![1_ydrVd61jD-b9xPBZ4MI-0w (1)](https://github.com/devrath/ComposeAlchemy/assets/1456191/65518e26-6d02-40e4-bd8a-fadf230d0105)

Jetpack Compose is a modern toolkit for creating beautiful UI components. It uses a declarative approach for building the UI. It works by `composing` the UI once and `re-composing` it repeatedly again and again. Important things to note here is managing the `state` of the composable here

<div align="center">

| `Contents` |
| ---------- |
| [`What is a State?`](https://github.com/devrath/ComposeAlchemy/wiki/Handling-Side-Effects#what-is-a-state) | 
| [`What is a Side-Effect?`](https://github.com/devrath/ComposeAlchemy/wiki/Handling-Side-Effects#what-is-a-side-effect) |
| [`Benefits of using Side-Effect?`](https://github.com/devrath/ComposeAlchemy/wiki/Handling-Side-Effects#benefits-of-using-side-effect) |
| [`Different side effects`](https://github.com/devrath/ComposeAlchemy/wiki/Handling-Side-Effects#different-side-effects) |

</div>



## `What is a State?`

<div align="center">

![1_2WXTpZRgyAyKdt4DsRggPg](https://github.com/devrath/ComposeAlchemy/assets/1456191/aec3e4be-83ad-4d7d-aa93-e8975cd99c68)

</div>

* A state can be considered a value in a UI component.
* `Example` can be a text that is considered for a `counter composable`, The value of the text can be considered as a state.
* The composable observes the state and updates the composable based on the value updated on the state.
* The state and event flow is unidirectional.


## `What is a Side-Effect?`
* Anything that escapes the scope of the function where it is called that would result in unpredictable re-compositions is called a state.
* Sometimes We require a state, to handle some scenarios like the below under certain conditions
  * Showing a snack bar
  * Navigating to a different screen
* So the side effect is called in a controlled environment that is aware of the life cycle of composable.
* Also the side effects such as `Updating the DB`, and making the network call` must be kept outside separately from the UI rendering logic to ensure the maintainability of the code.
* The compose library provides several effects to manage the side effects, by decoupling from the UI logic and executing a coroutine scope.
 
## `Benefits of using Side-Effect?`
* Separating the non-UI-related operation from UI-related operation, By doing so code remains responsive, and easier to understand and maintain.
* One of the applications involves logging the analytics operations which could help developers debug applications in a better way
* The use of SideEffect is beneficial when you need to perform actions that are not directly related to the UI rendering but are tied to the state changes in your composable.
* Use cases of side effects are 
  * Handling animation.
  * Interacting with external systems.
  * Performing One-Time Initialization such as setting up a connection to a Bluetooth device
  * Loading data from a file
  * Initializing a library.

## `Different side effects`

<div align="center">

| `Contents` |
| ---------- |
| [`Side Effect`](https://github.com/devrath/ComposeAlchemy/wiki/Side-Effects:-Side-Effect) | 
| [`Launched Effect`](https://github.com/devrath/ComposeAlchemy/wiki/Side-Effects:-Launched-Effect) | 
| [`Disposable Effect`](https://github.com/devrath/ComposeAlchemy/wiki/Handling-Side-Effects#disposable-effect) |
| [`RememberCoroutineScope`](https://github.com/devrath/ComposeAlchemy/wiki/Handling-Side-Effects#remember-coroutine-scope) |

</div>


### `Disposable Effect`
* Disposable effect is a composable function that is executed when the composable function is first loaded/rendered and it gets disposed of when the composable is removed from the UI hierarchy.
* This is useful when some clean-up operations need to be done when the composable is not in the UI hierarchy.
* Example `listeners` and `animations`.
* Use cases of this
  * Adding and removing event listeners
  * Starting and stopping animations
  * Bind and unbinding sensor resources such as Camera, LocationManager, etc
  * Managing database connections

**Output**
```kotlin
Timer is still working 1
Timer is still working 2
Timer is still working 3
Timer is still working 4
Timer is still working 5
Timer is still working 6
Dispose invoked
```

**Code**
```kotlin
@Composable
fun TypeDisposableEffect(navController: NavHostController) {

    val timeTaken = remember{ mutableIntStateOf(0) }

    Column(
        modifier = Modifier
            .fillMaxSize()
            .padding(10.dp),
        horizontalAlignment = Alignment.CenterHorizontally,
        verticalArrangement = Arrangement.Center,
    ) {

        DisposableEffect(Unit) {
            val scope = CoroutineScope(Dispatchers.Default)
            val job = scope.launch {
                while (true) {
                    delay(1000)
                    timeTaken.value += 1
                    println("Timer is still working ${timeTaken.value}")
                }
            }

            onDispose {
                job.cancel()
                println("Dispose invoked")
            }
        }

    }

}
```

### `Remember Coroutine Scope`
* We use remember co-routine scope when we want to launch a coroutine outside the composable but scoped to the lifecycle of the composable
```kotlin
@Composable
fun TypeRememberCoroutineScope(navController: NavHostController) {

    val custScope = rememberCoroutineScope()

    Column(
        modifier = Modifier
            .fillMaxSize()
            .padding(10.dp),
        horizontalAlignment = Alignment.CenterHorizontally,
        verticalArrangement = Arrangement.Center,
    ) {

        Column(
            modifier = Modifier
                .fillMaxWidth()
                .fillMaxHeight(),
            verticalArrangement = Arrangement.Center,
            horizontalAlignment = Alignment.CenterHorizontally
        ) {
            Button(
                onClick = {
                    custScope.launch {
                        delay(3000L)
                        println("Hello World!")
                    }
                }) {
                Text(
                    text = "Click here",
                    color = Color.White,
                    textAlign = TextAlign.Center
                )
            }
        }

    }

}
```