# TasksHub

Mobile Application Development — **Practical Tutorial 07: Persistent Storage & Local Notifications** (Department of Statistics & Computer Science, University of Kelaniya)[cite: 2].

## Overview

**TasksHub** is a React Native and Expo mobile application built with Expo Router using a hybrid navigation structure (bottom tabs paired with a modal/stack screen)[cite: 3, 4]. It demonstrates how to persist data locally across app restarts using `AsyncStorage`, trigger immediate local notifications with `expo-notifications`, pick profile images from the device gallery using `expo-image-picker`, and clear stored local data[cite: 2, 7, 9, 10].

## Key Features Implemented

- **Hybrid Navigation (`app/_layout.tsx` & `app/(tabs)/_layout.tsx`):** Configured root stack navigation alongside a bottom tab bar (`Dashboard` and `Profile`) using `@expo/vector-icons` (`MaterialCommunityIcons`) and foreground notification handling via `Notifications.setNotificationHandler`[cite: 4].
- **Add Task & Local Notifications (`app/add-task.tsx`):** Collects task details, validates required fields, reads and parses existing tasks from `AsyncStorage`, appends the new task object, serializes the updated array with `JSON.stringify()`, triggers an immediate local notification using `Notifications.scheduleNotificationAsync()`, and navigates back[cite: 5, 6].
- **Task Dashboard (`app/(tabs)/index.tsx`):** Uses `useFocusEffect` and `useCallback` to reload persisted tasks from `AsyncStorage` (`JSON.parse()`) whenever the Dashboard screen comes into focus, displaying saved tasks or an empty-state prompt[cite: 7].
- **Student Profile, Image Picker & Storage Reset (`app/(tabs)/profile.tsx`):** Loads and saves student profile details (`name`, `id`, and selected `imageUri`) under `studentProfile` in `AsyncStorage`, requests media library permission to crop and select a square avatar image via `expo-image-picker`, and provides a clear action using `AsyncStorage.clear()`[cite: 9, 10].

## Installed Packages

- `@react-native-async-storage/async-storage`[cite: 3]
- `expo-notifications`[cite: 3]
- `expo-image-picker`[cite: 3]
- `@expo/vector-icons`[cite: 3]

## Project Structure

```text
app/
├── _layout.tsx
├── add-task.tsx
└── (tabs)/
    ├── _layout.tsx
    ├── index.tsx
    └── profile.tsx
Output_Screens/
```[cite: 3, 11]

## Output Screenshots

Screenshots demonstrating task creation, local notifications, dashboard updates, profile saving, image picker selection, and clearing storage are saved in the `Output_Screens/` folder[cite: 6, 7, 10, 11].
