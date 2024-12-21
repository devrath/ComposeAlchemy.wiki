## `Need of box composable`
* Consider you have a composable and there are 2 children --> Here the composables are placed one above another
* But the catch is that We cannot arrange them in the position `w.r.t` to the container.
* As a solution we have box composable 

## `Example`
* Here we can place an image and view the `heart` icon on the bottom right of the image & top of the image.

**Code**

```kotlin
@Composable
fun BoxDemoScreen(modifier: Modifier = Modifier) {

    Box(
        contentAlignment = Alignment.BottomEnd
    ) {
        Box(modifier = Modifier
            .size(100.dp)
            .background(Color.Cyan))
        Box(modifier = Modifier
            .size(50.dp)
            .background(Color.Magenta))
    }

}

```

**Out-put**

<img src="https://github.com/user-attachments/assets/b8bf724b-8c97-4bd3-9dd6-e90f9c74d016" width="300" height="650" />
