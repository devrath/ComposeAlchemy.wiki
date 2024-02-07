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