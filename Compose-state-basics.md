## `What is a state`
* State is something that changes over time. Thus a value that changes over time is called a state 
* This is not a state ---> ```const val TIME_OUT = 500```
* This is kinda state but not completely a state -------> ```var count = 0```

## `Consider a primitive value as a state`
* Observe that on click even if I modify the primitive state variable, the `Recomposition` of the text is not triggered.
* Simple primitive states cannot tell composables when they get updated.
* The composable function needs to be recalled with a new value for recomposition to occur.
* This is because no mechanism behind the primitive variables tells composables for initiating the recomposition.
* This is the reason the `state` exists in composable. 

**`Code`**
```kotlin
private var counterState = 0
@Composable
fun StatesWithPrimitiveDemoScreen(modifier: Modifier = Modifier) {
    Scaffold(
        modifier = Modifier.fillMaxSize()
    ) { padding ->
        Box(
            modifier = Modifier.fillMaxSize().padding(padding),
            contentAlignment = Alignment.Center
        ) {
            Button(
                onClick = {
                    counterState++
                }
            ) {
                Text(text = "Current Value -> $counterState")
            }
        }
    }
}
```