# 🍽 MyRecipeApp (Jetpack Compose)

A simple Android app built with **Jetpack Compose**, **MVVM**, and **Retrofit**.
It fetches recipe categories from **TheMealDB API** and displays them in a grid.

---

## 📸 Screenshot
<img width="1080" height="2424" alt="image" src="https://github.com/user-attachments/assets/6855111d-371e-439c-9bd0-af9a4f974b4f" />

---

## ✨ Features
- Jetpack Compose UI
- MVVM Architecture
- Retrofit + Coroutines
- LazyVerticalGrid
- Coil image loading
- Loading & Error handling

---

## 🧱 Architecture
Compose UI

↓

MainViewModel

↓

Retrofit ApiService

---

## 📂 Project Structure
MainActivity.kt → App entry point

RecipeScreen.kt → Compose UI

MainViewModel.kt → State & business logic

ApiService.kt → Retrofit API

Category.kt → Data models

---

## 🛠 Tech Stack
- Kotlin
- Jetpack Compose
- ViewModel
- Retrofit
- Coroutines
- Coil
- Material 3

---

## 🌐 API
**TheMealDB**
GET https://www.themealdb.com/api/json/v1/1/categories.php


---

## 🚀 How to Run
1. Clone the repo
2. Open in Android Studio
3. Sync Gradle
4. Run on emulator or device

---

## ✅ Future Improvements
- Use StateFlow instead of mutableStateOf
- Add Repository layer
- Add Navigation & Details screen
- Improve error UI

---

## 📄 License
For learning and portfolio purposes.

↓

TheMealDB API
