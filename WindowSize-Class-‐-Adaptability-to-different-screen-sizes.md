# `Overview`
* Various screen displays in Android are becoming more and more important.
* In the earlier days handling the vast variety of devices with different sizes in Android was very challenging. 
* Now in Android, the area is expanded to more things such as `TV`, `FOLDABLES`, `DESKTOP` and any device imaginable
* Also the device must adapt and be responsive to things like `ORIENTATION`, `SIZES`, and other form factors.

# `How the Screens are Categorized`
The window size class categorizes the types as
* `Compact`
* `Medium`
* `Expanded`

<div align="center">

![0_TfCECrHpqL_6D4vK](https://github.com/devrath/ComposeAlchemy/assets/1456191/3720f2fc-39c9-4701-8cb9-8d67c075ef24)

</div>

* `Width` and `Height` are calculated separately.
* At any given time there are two types of device sizes, We refer to them as `portrait` and `landscape`.
 
# `Importance of width`
* At any given time we have the ability of vertical-scrolling.
* The availability of width is more prominent than the height.
* So, the available width is more important than the height.

# `Implementation`

#### `Step-1`:`Add the gradle lines`
```gradle
implementation(platform("androidx.compose:compose-bom:2023.08.00"))
implementation("androidx.compose.material3:material3-window-size-class")
```
#### `Step-2`:`Modifiy the set content block`
The variable needs to be passed in composable so that it can be used throughout the application.
```kotlin
setContent {
   MyTheme {
       val windowSize = calculateWindowSizeClass(this)
       // Passthis window-size to your composables
       OurComposable(windowSize)
   }
}     
```


