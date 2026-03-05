# My First Android App - Jetpack Compose

A simple Android application built with Kotlin and Jetpack Compose that demonstrates basic UI components, state management, and Material Design 3.

## Features

- ✅ Welcome greeting message that updates on button click
- ✅ Jetpack Compose for modern declarative UI
- ✅ Material Design 3 components
- ✅ Centered layout using Column
- ✅ State management with `mutableStateOf` and `remember`
- ✅ Light and dark theme support

## Project Structure

```
MyFirstApp/
├── app/
│   ├── src/
│   │   ├── main/
│   │   │   ├── java/com/example/myfirstapp/
│   │   │   │   ├── MainActivity.kt          (Main activity with GreetingScreen composable)
│   │   │   │   └── ui/theme/
│   │   │   │       └── Theme.kt             (Material Design theme)
│   │   │   ├── AndroidManifest.xml
│   │   │   └── res/
│   │   │       ├── values/
│   │   │       │   ├── strings.xml
│   │   │       │   └── styles.xml
│   │   │       └── mipmap/
│   │   │           └── ic_launcher.xml
│   │   └── test/
│   └── build.gradle
├── build.gradle (project)
└── settings.gradle
```

## Setup Instructions

### Prerequisites
- Android Studio (2022.2.1 or later recommended)
- Kotlin 1.9.0 or later
- Android SDK 34 (API level 34)
- Min SDK: 24 (Android 7.0)

### Step 1: Create a New Project
1. Open Android Studio
2. Click "New Project" → "Empty Compose Activity"
3. Configure the project:
   - Name: MyFirstApp
   - Package: com.example.myfirstapp
   - Language: Kotlin
   - Minimum SDK: API 24

### Step 2: File Structure
Create the following files in your project:

```
src/main/
├── java/com/example/myfirstapp/
│   ├── MainActivity.kt
│   └── ui/theme/
│       └── Theme.kt
└── AndroidManifest.xml
```

### Step 3: Add Files
1. **MainActivity.kt** - Copy the content from MainActivity.kt file
   - Location: `app/src/main/java/com/example/myfirstapp/MainActivity.kt`

2. **Theme.kt** - Copy the content from Theme.kt file
   - Location: `app/src/main/java/com/example/myfirstapp/ui/theme/Theme.kt`

3. **AndroidManifest.xml** - Update with the provided content
   - Location: `app/src/main/AndroidManifest.xml`

4. **build.gradle** - Update the module-level build.gradle with the provided content
   - Location: `app/build.gradle`

### Step 4: Sync and Build
1. Go to File → Sync Now (or use Ctrl+Alt+Y)
2. Wait for Gradle sync to complete
3. Build the project: Build → Make Project

### Step 5: Run the App
1. Create an Android Virtual Device (AVD) or connect a physical device
2. Click the "Run" button (green play icon) or press Shift+F10
3. Select your target device

## App Behavior

### Initial State
- Screen shows centered text: "Welcome to My First App"
- A "Click Me" button is displayed below the text

### After Button Click
- Text changes to: "Hello Android!"
- Button remains interactive for further clicks
- Text can be changed back if the button is clicked again

## Code Explanation

### MainActivity.kt
- **MainActivity**: Entry point of the app, extends ComponentActivity
- **GreetingScreen()**: Composable function that manages the UI
- Uses `remember` and `mutableStateOf` for state management
- `Column` layout centers content both horizontally and vertically
- `Button` uses `onClick` lambda to update the greeting state

### Theme.kt
- Defines Material Design 3 color schemes (light and dark)
- `MyFirstAppTheme`: Composable that applies theme to the app
- Automatically switches between light and dark themes based on system settings

## Technologies Used

- **Kotlin**: Programming language
- **Jetpack Compose**: Modern declarative UI toolkit
- **Material Design 3**: Google's design system
- **Android Architecture Components**: For lifecycle management

## Key Compose Concepts Used

1. **@Composable**: Functions that describe UI
2. **State Management**: `remember` and `mutableStateOf`
3. **Layout**: `Column` for vertical arrangement
4. **Material Components**: `Text`, `Button`, `Surface`
5. **Modifiers**: `fillMaxSize`, `padding`, etc.

## Customization Ideas

- Change button text
- Add more buttons with different actions
- Implement a counter that increments on clicks
- Add animations when text changes
- Change colors and fonts
- Add more UI elements (TextField, Image, etc.)

## Troubleshooting

### Gradle Sync Issues
- Update Android Studio to the latest version
- Clear cache: File → Invalidate Caches → Invalidate and Restart

### Build Errors
- Ensure compileSdk is set to 34 or higher
- Check that all dependencies are correctly specified
- Verify your Kotlin version matches the plugin version

### Runtime Crashes
- Check that the package name matches in all files
- Ensure AndroidManifest.xml has the correct activity reference
- Verify all imports are correct

## Resources

- [Jetpack Compose Documentation](https://developer.android.com/jetpack/compose/documentation)
- [Material Design 3 Guide](https://m3.material.io/)
- [Android Developers Site](https://developer.android.com/)
- [Kotlin Documentation](https://kotlinlang.org/docs/)

## License

This is a sample project for learning purposes.
