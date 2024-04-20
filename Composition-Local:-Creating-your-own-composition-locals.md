Sometimes you need to implement your composition locally.
* Providing `NavigationController` to different composables in your application.
* Implementing a `CustomTheme` for your application.


## `Different ways of providing composition locals`
Depending on the use case and the frequency of data changes
* [`staticCompositionLocalOf()`](https://github.com/devrath/ComposeAlchemy/wiki/Composition-Local:-Creating-your-own-composition-locals#staticcompositionlocalof)
* [`compositionLocalOf()`]()

### `staticCompositionLocalOf()`
* When we use this, Any change in the `composition-local` will cause the entire UI to be re-drawn.
* When the value of the `composition-local` does not change often, we use `staticCompositionLocalOf`.
* A good place to use it is a `navController` in the app. 
* Several composables might use the `navController` but passing the `navController` in the hierarchy in several places might become inconvenient especially if multiple places there are many navigations happen.

#### `Example implementations of staticCompositionLocalOf`
* [`Providing values to the composition local: Example usage of NavController`](https://github.com/devrath/ComposeAlchemy/wiki/Composition-Local:-Creating-your-own-composition-locals#providing-values-to-the-composition-local-example-usage-of-navcontroller)
* [`Using custom composition local: Example usage of NavController`](https://github.com/devrath/ComposeAlchemy/wiki/Composition-Local:-Creating-your-own-composition-locals#using-custom-composition-local-example-usage-of-navcontroller)

#### `Providing values to the composition local: Example usage of NavController`
**CompositionLocals.kt**
```kotlin
val LocalNavigationProvider = staticCompositionLocalOf<NavHostController> { error("No navigation host controller provided.") }
```
* This creates a static `compositionLocal` of type `NavHostController`
* During creation, you can assign a default value to use. In this case, you can’t assign a default value to `CompositionLocal` because the `navigationController` lives within the composables of `MainActivity.kt`. Instead, we throw an error.
* Remember, It is important to decide if the `compositionLocal` needs a default value now or to be provided later. So we can do such a way that if it's not provided later, We throw an error. 
* _**Best practice**_ is to start the variable name with `Local` so that other developers are aware of its purpose it.

**MainActivity.kt**
```kotlin
@AndroidEntryPoint
class MainActivity : ComponentActivity() {
 
  override fun onCreate(savedInstanceState: Bundle?) {
    super.onCreate(savedInstanceState)

    setContent {
      // Wrap your theme with the composition-local-provider block and provide a default value.
      CompositionLocalProvider(LocalNavigationProvider provides rememberNavController()) {

        ToReadListTheme {
          // Get the navController from the local-navigation-provider
          val navController = LocalNavigationProvider.current

          NavHost(navController = navController, startDestination = "booklist") {
            composable("booklist") {
              // Individual screen 
              BookListScreen(books)
            }
          }

        }
      }
    }
  }
}
```
* `CompositionLocalProvider` helps bind your CompositionLocal with its value.
* `LocalNavigationProvider` is the name of your own CompositionLocal.
* provides the [infix](https://kotlinlang.org/docs/functions.html#infix-notation) function that you call to assign the default value to your CompositionLocal.
* `rememberNavController()` — the composable function that provides the navController as the default value.

**BookListScreen.kt**
```kotlin
@Composable
fun BookListScreen(
  books: List<Book>
) {
  val navigationController = LocalNavigationProvider.current
  FloatingActionButton(onClick = { navigationController.navigate("search") }) { ... }
}
```

#### `Using custom composition local: Example usage of NavController`


