![1_rtPw9vMKV31rckXABZqKPA](https://github.com/user-attachments/assets/a5ea0d8e-a9e3-4934-8ac1-bda912fd0025)

## `Why do modifiers exist`
* In simpler terms, A Modifier is used to modify a composable.
* More analysis 
  * Some `composables` have properties that are specific to that composable like a `Text` having a font. 
  * But some properties are universal to all the composables like `adding background`, `adding on-click`, etc.
  * So these universal properties can be applied to any composable using a builder pattern and applied instead of adding all of them all the time. This is the reason the modifiers exist. 

## `Spacings`
* The padding for a `composable` decreases the space available for child composables.

## `Window Insets`