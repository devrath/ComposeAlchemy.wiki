## `When to use derivedStateOf`
* This state is used when we want to increase the performance of composables 🏃‍♀️ by updating the UI only when necessary which saves the number of re-composition counts


### `How normal state updation happens`
* Observe initially first time the composable is composed all the composables are composed from `column` till the `text` composable
* When we click the button and update the state by incrementing it, thus updating the `mutableState`, the `Parent root` is composed then the `column composable` is composed. Notice the `Button` & `Text` is not `re-composed`. 
 

**output**
```kotlin
Composition occurs
Counter READ: false
Column is composed
Button is composed
Click invoked - New value of count = 1
Composition occurs
Counter READ: false
Column is composed
Click invoked - New value of count = 2
Composition occurs
Counter READ: false
Column is composed
Click invoked - New value of count = 3
Composition occurs
Counter READ: false
Column is composed
Click invoked - New value of count = 4
Composition occurs
Counter READ: true
Column is composed
```

**code**

```kotlin
@Composable
fun DerivedStateDemo() {

    Log.d("TypeDerivedState-Demo","Composition occurs")
    // We have a state defined in the composable
    var counter by remember { mutableIntStateOf(0) }
    Log.d("TypeDerivedState-Demo","Counter READ: ${counter>3}")

    Column(
        modifier = Modifier.fillMaxSize(),
        verticalArrangement = Arrangement.Center,
        horizontalAlignment = Alignment.CenterHorizontally
    ) {
        Log.d("TypeDerivedState-Demo", "Column is composed")
        Button(
            onClick = {
                counter += 1
                Log.d("TypeDerivedState-Demo", "Click invoked - New value of count = $counter")
            }
        ) {
            Log.d("TypeDerivedState-Demo", "Button is composed")
            Text(text = "CLICK")
        }
    }
}

```
