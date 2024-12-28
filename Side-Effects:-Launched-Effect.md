## `About Launched Effect`


## `Practical Demo Sample-1`


## `Practical Demo Sample-2`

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