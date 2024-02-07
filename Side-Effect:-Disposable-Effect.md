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