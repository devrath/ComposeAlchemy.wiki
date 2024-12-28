### What is a Side effect
* A Compose should be side-effect free, But what is even a side-effect ----> [`We can see an example here`](https://github.com/devrath/ComposeAlchemy/wiki/Compose-state-basics#consider-with-a-compose-state-with-side-effect) 
* SideEffect in Jetpack compose is a `function call` which is `not a composable function` **but** `inside a composable function`.

```kotlin
@Composable
fun StatesWithSideEffectDemoScreen(modifier: Modifier = Modifier) {
    var counterState by remember { mutableIntStateOf(0) }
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
                counterState++
                Text(text = "Current Value -> $counterState")
            }
        }
    }
}
```

```kotlin
@Composable
fun StatesWithSideEffectDemoScreen(modifier: Modifier = Modifier) {
    var counterState by remember { mutableIntStateOf(0) }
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
