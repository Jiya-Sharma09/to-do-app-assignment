# Simple To-Do App (Flutter Developer Intern Assignment — BRT Multi Software LLP)

A clean, single-screen Flutter To-Do app with in-memory state, light/dark theming via Provider, and a short splash screen on launch.

## Features
- Splash screen on app launch
- Add a task via a Floating Action Button that opens a dialog
- View all tasks in a scrollable list
- Mark a task complete/incomplete (checkbox or tap on the row)
- Delete a task, with a confirmation dialog before removal
- Empty state message when there are no tasks
- Progress summary card ("X of Y completed") with a color-coded progress bar
- Light/dark mode toggle (top-right icon), managed via Provider

## Setup Instructions
1. Ensure Flutter SDK is installed (`flutter doctor` should show no blocking issues).
2. Clone the repo and run:
   ```
   flutter pub get
   flutter run
   ```
3. To build a release APK:
   ```
   flutter build apk --release
   ```
   The APK will be at `build/app/outputs/flutter-apk/app-release.apk`.

## Flutter Version Used
Flutter 3.x (stable channel), Dart SDK ^3.4.0

## Packages Used
- `provider: ^6.1.2` — used for light/dark theme state management (`ThemeProvider` as a `ChangeNotifier`, consumed via `Consumer`/`context.watch`)
- `cupertino_icons` — default template dependency

## Project Structure
```
lib/
  main.dart                    -> App entry point, ChangeNotifierProvider + MaterialApp setup
  theme.dart                   -> AppTheme (light/dark ThemeData)
  models/
    task.dart                  -> Task model
  providers/
    theme_provider.dart        -> ThemeProvider (ChangeNotifier) for theme toggling
  screens/
    splash_screen.dart         -> Splash screen, auto-navigates to home after a short delay
    todo_home_page.dart        -> Main screen: task list, add/delete dialogs, progress card
```

## Short Answers

**1. Difference between StatelessWidget and StatefulWidget?**
A `StatelessWidget` has no internal mutable state — once built, it only changes if its parent rebuilds it with new input. A `StatefulWidget` holds a separate `State` object that can change over time and call `setState()` to trigger a rebuild, which is what this app's task list needs.

**2. What is setState() used for in Flutter?**
`setState()` tells Flutter that the internal state of a widget has changed, so it should re-run `build()` and update the UI. In this app it's called whenever a task is added, toggled, or deleted.

**3. Difference between ListView and Column?**
`Column` lays out all its children at once, unconstrained-height, and doesn't scroll — it can overflow if content exceeds the screen. `ListView` lazily builds/scrolls its children and is meant for lists that may exceed the viewport, which is why it's used for the task list here.

**4. How would you handle an API call in Flutter?**
Typically using `http` or `dio` inside an async method, wrapped in try/catch, updating state via `setState()`/a state management solution (Provider, Riverpod, Bloc) on success or failure, and showing a loading indicator while the `Future` is pending — often with `FutureBuilder` for simple cases.

**5. What is the purpose of pubspec.yaml?**
It's the project's manifest — it declares the app's name, version, SDK constraints, dependencies/dev dependencies, and assets (fonts, images), and is what `flutter pub get` reads to fetch packages.

**6. Which Flutter project or feature have you worked on that you are most proud of, and what was your contribution?**
I'm most proud of an AI-powered notes app I'm currently building solo — a Node.js/Express/Prisma/PostgreSQL backend with JWT auth and Gemini-powered summarization and revision Q&A endpoints, paired with a Flutter frontend using Provider for state management. I designed and built the entire backend myself (schema, auth, rate-limiting, AI integration) and am now building out the frontend, which has given me a much deeper understanding of full-stack ownership than working on just one layer. I've also worked on Trackster, an AI-powered task management app (Flutter, Firebase, Gemini API), where I contributed the Flutter frontend.
