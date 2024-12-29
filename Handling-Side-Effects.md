![1_ydrVd61jD-b9xPBZ4MI-0w (1)](https://github.com/devrath/ComposeAlchemy/assets/1456191/65518e26-6d02-40e4-bd8a-fadf230d0105)

Jetpack Compose is a modern toolkit for creating beautiful UI components. It uses a declarative approach for building the UI. It works by `composing` the UI once and `re-composing` it repeatedly again and again. Important things to note here is managing the `state` of the composable here

<div align="center">

| `Contents` |
| ---------- |
| [`What is a State?`](https://github.com/devrath/ComposeAlchemy/wiki/Handling-Side-Effects#what-is-a-state) | 
| [`What is a Side-Effect?`](https://github.com/devrath/ComposeAlchemy/wiki/Handling-Side-Effects#what-is-a-side-effect) |
| [`Benefits of using Side-Effect?`](https://github.com/devrath/ComposeAlchemy/wiki/Handling-Side-Effects#benefits-of-using-side-effect) |
| [`SideEffect in simpler terms`](https://github.com/devrath/ComposeAlchemy/wiki/Handling-Side-Effects#sideeffect-in-simpler-terms) |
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


## `SideEffect in simpler terms`
* A Compose should be side-effect free, But what is even a side-effect ----> [`We can see an example here`](https://github.com/devrath/ComposeAlchemy/wiki/Compose-state-basics#consider-with-a-compose-state-with-side-effect) 
* SideEffect in Jetpack compose is a `function call` which is `not a composable function` **but** `inside a composable function`.

| `No side-effect ` | `There is Side-effect` |
| ----------------- | ---------------------- |
| <img width="589" alt="Screenshot 2024-12-28 at 10 08 31 AM" src="https://github.com/user-attachments/assets/efa31173-3925-4133-8ede-7254e0967012" /> | <img width="603" alt="Screenshot 2024-12-28 at 10 08 25 AM" src="https://github.com/user-attachments/assets/803b6787-a3b6-4142-8c70-aa2b6c22d9d1" /> |


* Another example of a side effect 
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
* If side effects occur in a compose, There are effect handlers to handle these effects. So they are called `effect handlers`.


## `Different side effects`

<div align="center">

| `Contents` |
| ---------- |
| [`Side Effect`](https://github.com/devrath/ComposeAlchemy/wiki/Side-Effects:-Side-Effect) | 
| [`Launched Effect`](https://github.com/devrath/ComposeAlchemy/wiki/Side-Effects:-Launched-Effect) | 
| [`Disposable Effect`](https://github.com/devrath/ComposeAlchemy/wiki/Side-Effect:-Disposable-Effect) |
| [`RememberCoroutineScope`](https://github.com/devrath/ComposeAlchemy/wiki/Side-Effects:-RememberCoroutineScope) |
| [`ProduceState`](https://github.com/devrath/ComposeAlchemy/wiki/Side-Effect:-Produce-State) |
| [`derivedStateOf`](https://github.com/devrath/ComposeAlchemy/wiki/Side-Effect:-derivedStateOf) |
| [`rememberUpdatedState`](https://github.com/devrath/ComposeAlchemy/wiki/Side-Effect:-rememberUpdatedState) |

</div>