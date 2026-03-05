# Quick Start Guide - MyFirstApp

## 📱 What You're Building

A simple Android app with:
- Text that says "Welcome to My First App"
- A button labeled "Click Me"
- When clicked, the text changes to "Hello Android!"
- Everything is centered and uses Material Design 3

## ⚡ 5-Minute Setup

### 1. Create the Android Project (2 min)
```
1. Open Android Studio
2. File → New → New Project
3. Select "Empty Compose Activity"
4. Name: MyFirstApp
5. Package: com.example.myfirstapp
6. Language: Kotlin
7. Minimum SDK: API 24
8. Click Finish
```

### 2. Add the Files (1 min)
Copy these three files into your project:

| File | Destination |
|------|-------------|
| `MainActivity.kt` | `app/src/main/java/com/example/myfirstapp/MainActivity.kt` |
| `Theme.kt` | `app/src/main/java/com/example/myfirstapp/ui/theme/Theme.kt` |
| `build.gradle` | `app/build.gradle` (replace the dependencies section) |

### 3. Sync and Run (2 min)
```
1. File → Sync Now
2. Wait for sync to complete
3. Click Run ▶️ (green play button)
4. Select an emulator or device
5. App launches!
```

## 🎯 Understanding the Code

### The Three Main Components

#### 1. **MainActivity.kt** - The Entry Point
```kotlin
class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContent {
            MyFirstAppTheme {
                Surface(...) {
                    GreetingScreen()
                }
            }
        }
    }
}
```
- This is where the app starts
- Sets up the theme and displays the GreetingScreen

#### 2. **GreetingScreen()** - The UI
```kotlin
@Composable
fun GreetingScreen() {
    val (greeting, setGreeting) = remember { mutableStateOf("Welcome to My First App") }
    
    Column(...) {
        Text(text = greeting, ...)
        Button(onClick = { setGreeting("Hello Android!") }) {
            Text("Click Me")
        }
    }
}
```
- `remember { mutableStateOf() }` stores the text that can change
- `Text()` displays the greeting
- `Button()` changes the greeting when clicked
- `Column()` arranges items vertically and centers them

#### 3. **Theme.kt** - The Styling
```kotlin
@Composable
fun MyFirstAppTheme(darkTheme: Boolean = isSystemInDarkMode(), content: @Composable () -> Unit) {
    val colorScheme = when {
        darkTheme -> DarkColorScheme
        else -> LightColorScheme
    }
    MaterialTheme(colorScheme = colorScheme, content = content)
}
```
- Defines colors for light and dark modes
- Automatically applies Material Design 3

## 🔍 Key Concepts Explained

### State Management
```kotlin
val (greeting, setGreeting) = remember { mutableStateOf("Welcome to My First App") }
```
- `mutableStateOf()` creates a variable that can change
- `remember` keeps its value even when the app recomposes
- When you call `setGreeting("Hello Android!")`, the UI updates automatically

### Composable Functions
```kotlin
@Composable
fun GreetingScreen() { }
```
- Functions marked with `@Composable` describe UI
- They can use state and respond to user actions
- Jetpack Compose automatically updates the UI when state changes

### Layout Modifiers
```kotlin
Column(
    modifier = Modifier.fillMaxSize().padding(16.dp),
    verticalArrangement = Arrangement.Center,
    horizontalAlignment = Alignment.CenterHorizontally
)
```
- `fillMaxSize()` - takes up the entire screen
- `padding(16.dp)` - adds space around content
- `Arrangement.Center` - centers items vertically
- `Alignment.CenterHorizontally` - centers items horizontally

## 🛠️ Troubleshooting

### App won't compile
```
✓ Check: Is Kotlin version 1.9.0 or later?
✓ Check: Are all files in the right directories?
✓ Fix: File → Invalidate Caches → Invalidate and Restart
```

### Can't find GreetingScreen
```
✓ Check: Is GreetingScreen() defined in MainActivity.kt?
✓ Check: Did you copy the full MainActivity.kt content?
```

### Theme errors
```
✓ Check: Is Theme.kt in app/src/main/java/com/example/myfirstapp/ui/theme/ ?
✓ Check: Is the package name correct?
```

### Gradle sync failures
```
✓ Check: Do you have internet connection?
✓ Check: Are all dependency versions correct?
✓ Fix: File → Sync Now (again)
```

## 📚 What You Learned

✅ How to create an Android project with Jetpack Compose
✅ How to use state management (`remember`, `mutableStateOf`)
✅ How to build UI with Composable functions
✅ How to layout items with Column and modifiers
✅ How to handle button clicks
✅ How to apply Material Design 3 themes

## 🚀 Next Steps

Try these modifications:

1. **Change the button text**: Replace "Click Me" with something else
2. **Change colors**: Modify the primary color in Theme.kt
3. **Add another button**: Create a "Reset" button that changes text back
4. **Add a counter**: Show how many times the button was clicked
5. **Add more text**: Display another Text() below the button

## 📖 Useful Resources

- [Jetpack Compose Basics](https://developer.android.com/jetpack/compose/basics)
- [Material Design 3](https://m3.material.io/)
- [Kotlin Documentation](https://kotlinlang.org/docs/home.html)
- [Android Developer Guide](https://developer.android.com/)

## 💡 Pro Tips

### Use Preview for Faster Development
Add this to see UI changes instantly:
```kotlin
@Preview(showBackground = true)
@Composable
fun GreetingPreview() {
    MyFirstAppTheme {
        GreetingScreen()
    }
}
```

### Use Logcat to Debug
View logs while running:
- View → Tool Windows → Logcat
- Filter by tag name or package name

### Hot Reload
After making changes, click "Run" again to see changes instantly without rebuilding

## ❓ FAQ

**Q: Why do I need `remember`?**
A: Without it, state resets every time the UI recomposes. `remember` persists the value.

**Q: Can I click the button multiple times?**
A: Yes! Each click changes the text to "Hello Android!" again (toggle behavior).

**Q: How do I add an image?**
A: Put a PNG in `res/drawable/`, then use:
```kotlin
Image(painter = painterResource(R.drawable.my_image), contentDescription = "")
```

**Q: How do I test on a real phone?**
A: Enable USB debugging, connect via USB, and select your phone when clicking Run.

---

**Happy coding! Your first Android app is ready.** 🎉
