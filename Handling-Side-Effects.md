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
| [`Side Effect`](https://github.com/devrath/ComposeAlchemy/wiki/Handling-Side-Effects#side-effect) | 
| [`Launched Effect`](https://github.com/devrath/ComposeAlchemy/wiki/Handling-Side-Effects#launched-effect) | 
| [`Disposable Effect`](https://github.com/devrath/ComposeAlchemy/wiki/Handling-Side-Effects#disposable-effect) |
| [`RememberCoroutineScope`](https://github.com/devrath/ComposeAlchemy/wiki/Handling-Side-Effects#remember-coroutine-scope) |

</div>

### `Side Effect`
* Side effects are operations that are not directly related to the rendering of UI elements but may have an impact on the application state

**Demo**
<div align="center">
  <img src="https://github.com/devrath/ComposeAlchemy/assets/1456191/f3f07189-5de3-40c7-852c-4db44a51b0c9" width="150" height="300">
</div>

**Observation**
* Note that the `side-effect` of a composable is triggered when its enclosed composable is composed. 
* You can observe that when on click of a button we update the state, All other composables are re-composed but the button composable is not recomposed so the side-effect of the composable is not composed. 
* An interesting observation here is how the composition occurs top composable is composed then the children.
* Also all the composables are composed and then the side-effect is triggered on the order of composition. 

**Output**
```kotlin
// <---------------------------- Initial Composition --------------------------------->
Root composable is composed
(BLUE) composable is composed
(GREEN) composable is composed
Button composable is composed
(RED) composable is composed
Root Side effect is triggered
Blue composable Side effect is triggered
Green composable Side effect is triggered
Button composable Side effect is triggered
Red composable Side effect is triggered
// <----------- Click the button for the first time to update the counter  ----------->
Root composable is composed
(BLUE) composable is composed
(GREEN) composable is composed
(RED) composable is composed
Root Side effect is triggered
Blue composable Side effect is triggered
Green composable Side effect is triggered
Red composable Side effect is triggered
```

**Code**
```kotlin
@Composable
fun TypeSideEffect(navController: NavHostController) {

    val count = remember { mutableIntStateOf(0) }

    // Use SideEffect to log the current value of count
    SideEffect {
        // Called on every recomposition
        println("Root Side effect is triggered")
    }

    println("Root composable is composed")

    Column(
        modifier = Modifier
            .background(color = Color.Blue)
            .fillMaxSize()
            .padding(30.dp)
    ) {

        println("(BLUE) composable is composed")

        SideEffect {
            // Called on every recomposition
            println("Blue composable Side effect is triggered")
        }

        Column(
            modifier = Modifier
                .weight(1f).fillMaxWidth()
                .height(100.dp)
                .background(Color.Green),
            verticalArrangement = Arrangement.Center,
            horizontalAlignment = Alignment.CenterHorizontally
        ) {

            println("(GREEN) composable is composed")

            SideEffect {
                // Called on every recomposition
                println("Green composable Side effect is triggered")
            }

            Text(
                text = "${count.value}",
                color = Color.Magenta,
                fontSize = 38.sp
            )

            Spacer(modifier = Modifier.height(40.dp))

            Button(onClick = { count.value++ }) {
                println("Button composable is composed")
                Text(text = "Increase count")

                SideEffect {
                    // Called on every recomposition
                    println("Button composable Side effect is triggered")
                }
            }
        }

        Column(
            modifier = Modifier
                .weight(1f).fillMaxWidth()
                .height(100.dp)
                .background(Color.Red),
            verticalArrangement = Arrangement.Center,
            horizontalAlignment = Alignment.CenterHorizontally
        ) {

            println("(RED) composable is composed")

            SideEffect {
                // Called on every recomposition
                println("Red composable Side effect is triggered")
            }
        }
    }

}
```
### `Launched Effect`

**Demo**
<div align="center">
  <img src="https://github.com/devrath/ComposeAlchemy/assets/1456191/427617e2-c0af-4f1d-a419-9e7e09926deb" width="150" height="300">
</div>

**Observation**
* Launched effect is a composable function, That executes the side-effect in a separate co-routine scope.
* This effect is useful for executing operations that are long-running and that might take more time to execute such as network calls or animations without blocking the UI thread.
* Use cases for launched effect
  * Fetching Data from a Network
  * Performing Image Processing
  * Updating a Database
* We can use the `key` field in the composable of `LaunchedState` to prevent/control the composition, Because sometimes the long-running operation might take longer time to execute, and in between, we need to prevent unnecessary composition.

**output**
```kotlin
// <----------- Initially when the composable is composed for the first time  ----------->
Root composable is composed
Column composable is composed
Column composable (parent of button) is composed
List is displayed
LaunchedEffect is invoked :--> Before fetching the data
Before calling API
Root composable is composed
Column composable is composed
Column composable (parent of button) is composed
Loader is shown
Inside API call
After calling API
LaunchedEffect is invoked :--> After fetching the data
Root composable is composed
Column composable is composed
Column composable (parent of button) is composed
List is displayed
// <----------- When we clicked the button to fetch data again  ----------->
Button click invoked
Root composable is composed
Column composable is composed
Column composable (parent of button) is composed
Loader is shown
Inside API call
Root composable is composed
Column composable is composed
Column composable (parent of button) is composed
List is displayed
```

```kotlin
@Composable
fun TypeLaunchedEffect(navController: NavHostController) {

    val isLoaderDisplayed = remember { mutableStateOf(false) }
    val data = remember { mutableStateOf(listOf<String>()) }

    println("Root composable is composed")

    Column(
        modifier = Modifier
            .fillMaxSize()
            .padding(10.dp),
        horizontalAlignment = Alignment.CenterHorizontally,
        verticalArrangement = Arrangement.Center,
    ) {

        println("Column composable is composed")


        // This side effect is launched only when the boolean value is true(Initially its false)
        LaunchedEffect(key1 = isLoaderDisplayed.value){

            println("LaunchedEffect is invoked :--> Before fetching the data")

            // Perform a long running operation that takes time
            data.value = fetchData()

            println("LaunchedEffect is invoked :--> After fetching the data")

            // Reset to false
            isLoaderDisplayed.value = false;
        }


        Column(
            modifier = Modifier.fillMaxSize(),
            horizontalAlignment = Alignment.CenterHorizontally,
            verticalArrangement = Arrangement.Center,
        ) {

            println("Column composable (parent of button) is composed")

            AppButton(text = "Fetch Data"){
                isLoaderDisplayed.value = true
                println("Button click invoked")
            }
            if (isLoaderDisplayed.value) {
                // Show a loading indicator
                CircularProgressIndicator()

                println("Loader is shown")
            } else {
                // Show the data
                LazyColumn {
                    items(data.value.size) { index ->
                        Text(text = data.value[index])
                    }
                }
                println("List is displayed")
            }
        }

    }

}

// Simulate a network call by suspending the coroutine for 2 seconds
private suspend fun fetchData(): List<String> {
    // Simulate a network delay
    delay(2000)
    return listOf("Item 1", "Item 2", "Item 3", "Item 4", "Item 5",)
}
```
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