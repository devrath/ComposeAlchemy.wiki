

**Code**
```kotlin``
@OptIn(ExperimentalLayoutApi::class)
@Composable
fun FlowLayoutDemoScreen(modifier: Modifier = Modifier) {

    var isExpanded by remember { mutableStateOf(false) } // State to track expansion

    val items = (1..40).toList() // Sample data

    Column(
        modifier = Modifier
            .fillMaxSize()
            .padding(16.dp),
        horizontalAlignment = Alignment.CenterHorizontally,
        verticalArrangement = Arrangement.Center,
    ) {

        FlowRow(
            modifier = Modifier
                .fillMaxWidth()
                .padding(8.dp),
            horizontalArrangement = Arrangement.spacedBy(12.dp),
            verticalArrangement = Arrangement.spacedBy(8.dp),
            maxItemsInEachRow = Int.MAX_VALUE
        ) {

            // Show only the first few items when collapsed, show all when expanded
            val visibleItems = if (isExpanded) items else items.take(10)
            val expandedItemsIndicator = if (isExpanded) Icons.Default.KeyboardArrowUp else Icons.Default.KeyboardArrowDown
            val description = if (isExpanded) "Collapse" else "Expand"
            
            // Render visible items
            visibleItems.forEach { item ->
                AssistChip(
                    onClick = {},
                    label = { Text("Item-$item") }
                )
            }

            // Expand/Collapse Indicator
            if (items.size > 10) {
                IconButton(
                    onClick = { isExpanded = !isExpanded } // Toggle expand/collapse
                ) {
                    Icon(
                        imageVector = expandedItemsIndicator,
                        contentDescription = description
                    )
                }
            }
        }
    }

}
```

**Output**
[demo.webm](https://github.com/user-attachments/assets/c7e48f3d-29af-438f-ae52-5c3bca2aba80)

