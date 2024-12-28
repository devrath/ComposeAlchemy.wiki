## `About Disposable Effect`

* Disposable effect is a composable function that is executed when the composable function is first loaded/rendered and it gets disposed of when the composable is removed from the UI hierarchy.
* This is useful when some clean-up operations need to be done when the composable is not in the UI hierarchy.
* Example `listeners` and `animations`.
* Use cases of this
  * Adding and removing event listeners
  * Starting and stopping animations
  * Bind and unbinding sensor resources such as Camera, LocationManager, etc
  * Managing database connections

## `Disposable Effect: Example-1`
* Observing the lifecycle changes in the composable


## `Disposable Effect: Example-2`
* Launching a Job and canceling in a composable 

**Output**
```kotlin
<!------------------ When the screen is first loaded ------------------------!>
Root composable composition occurs
Column composable composition occurs
DisposableEffect scope is invoked
Timer is still working 1
Timer is still working 2
Timer is still working 3
Timer is still working 4
<!----- When we press the back button so composable is destroyed ------------!>
Dispose invoked
```

**Observation**
* Note all the composables are composed only then the `DisposableEffect` scope is entered
* When we press the back button composables are destroyed, note now the `Dispose` is triggered from the `DisposableEffect` 

**Code**
```kotlin
@Composable
fun TypeDisposableEffect(navController: NavHostController) {

    val timeTaken = remember{ mutableIntStateOf(0) }

    println("Root composable composition occurs")

    Column(
        modifier = Modifier
            .fillMaxSize()
            .padding(10.dp),
        horizontalAlignment = Alignment.CenterHorizontally,
        verticalArrangement = Arrangement.Center,
    ) {

        println("Column composable composition occurs")

        DisposableEffect(Unit) {

            println("DisposableEffect scope is invoked")

            val scope = CoroutineScope(Dispatchers.Default)
            val job = scope.launch {
                while (timeTaken.value<4) {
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