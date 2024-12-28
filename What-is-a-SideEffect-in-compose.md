### What is a Side effect
* A Compose should be side-effect free, But what is even a side-effect ----> [`We can see an example here`](https://github.com/devrath/ComposeAlchemy/wiki/Compose-state-basics#consider-with-a-compose-state-with-side-effect) 
* SideEffect in Jetpack compose is a `function call` which is `not a composable function` **but** `inside a composable function`.

| `No side-effect ` | `There is Side-effect` |
| ----------------- | ---------------------- |
| <img width="589" alt="Screenshot 2024-12-28 at 10 08 31 AM" src="https://github.com/user-attachments/assets/efa31173-3925-4133-8ede-7254e0967012" /> | <img width="603" alt="Screenshot 2024-12-28 at 10 08 25 AM" src="https://github.com/user-attachments/assets/803b6787-a3b6-4142-8c70-aa2b6c22d9d1" /> |


* Another example of side effect 
```kotlin
@Composable
fun NumberGuessDemoScreen() {

    normalFunction() // --> This is also a side effect 
    
    Column(
        verticalArrangement = Arrangement.Center,
        horizontalAlignment = Alignment.CenterHorizontally
    ) {
        
    }
}
```

### What are the effect handlers
* If side effects occur in a compose, There are effect handlers to handle these effects. So they are called `effect handlers`.



