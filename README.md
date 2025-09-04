# Anonymous Note Drop (SwiftUI)

Anonymous Note Drop is a SwiftUI-based iOS app where users can post short anonymous notes, like notes and comments, reply to comments, and maintain a limited anonymous profile with preset avatars. The app is built as a team project for demonstrating iOS development fundamentals, uplift features, and special requirements.

---

## 📱 Features
- Anonymous profiles with preset avatars
- Post short text notes (no photos)
- Like notes
- Comment and reply to comments (one-level nesting)
- Like comments
- Feed sorted by Hot (likes) and New (time)
- Inbox (UIKit TableView) for likes/comments/replies
- Profile screen with avatar picker and stats
- Push & Local notifications
- Localization (English/Thai)
- Smooth SwiftUI animations

---

## 🛠 Tech Stack
- **SwiftUI + UIKit interop**
- **Firebase (Firestore, FCM)** for data and notifications
- **SPM dependencies**: Alamofire, SwiftKeychainWrapper, Kingfisher (optional), Lottie (optional)
- **MVVM / CLEAN architecture with Combine**

---

## 📂 Project Structure
```
App/              # AppCoordinator, Theme
Data/             # Firebase services, Repositories
Domain/           # Entities, UseCases, Protocols
Presentation/     # SwiftUI Views & ViewModels (Feed, Compose, Inbox, Profile)
Services/         # Keychain, Alias, Notifications, Validation
Config/           # AppConfig, Firebase plist
Tests/            # Unit tests & UI tests
```

---

## 🚀 Getting Started

### Prerequisites
- Xcode 15+
- Swift 5.9+
- A Firebase project with Firestore + Messaging enabled

### Setup
1. Clone the repository:
   ```bash
   git clone https://github.com/<org>/AnonymousNoteDrop.git
   cd AnonymousNoteDrop
   ```
2. Add your Firebase config file:
   - Place `GoogleService-Info.plist` into `Config/Firebase/`
3. Install dependencies (SPM will auto-resolve on Xcode open)
4. Run on simulator or device

---

## 👥 Team Workflow
- Branches: `main` (release), `dev` (integration), `feature/*` (tasks)
- Pull Requests required for merging into `dev`
- Protect `main` and `dev`
- Commit convention: `feat(feed): add hot/new toggle`

---

## 📆 Timeline (2 Weeks)
- Week 1: Setup, Feed, Compose, Profiles
- Week 2: Comments/Replies, Inbox, Notifications, Localization, Polish

---

## ✅ Requirements Covered
- **Fundamentals**: UINavigationController, UITabBarController, Modal, UITableView, UICollectionView, Alamofire, UserDefaults, Custom font
- **Uplift (5)**: Keychain, Local notifications, SPM libs, Localization (EN/TH), Animations
- **Special (2)**: Push notifications, MVVM/CLEAN + Combine

---

## 📸 Demo Script
1. Post a note
2. Like it
3. Comment on it
4. Reply to a comment
5. Show Profile (avatar picker & stats)
6. Show Inbox

---

## 📜 License
MIT License (or course default)

---
