# 🃏 Card Game: Complete Guide & Specifications

Official documentation and game guide for the Android game **Card** (`com.apksafe.cardgame`).

---

## 📌 Game Overview
* **App Name**: Card
* **Package ID**: `com.apksafe.cardgame`
* **Architecture**: Kotlin, Jetpack Compose, Room Database, Material Design 3
* **Network Model**: Network-Aware Multiplayer & Local Offline Secure Auth

---

## 🛡️ 1. Secure Local Account System (Offline Security)
The game uses a local authentication system that is stored in encrypted form in the device’s secure storage:

1. **Password Hashing**:
   * Each new account generates a *cryptographic random salt* (16 bytes).
   * The password is hashed using the **SHA-256** algorithm along with the salt (`SHA-256(password + salt)`).
   * Plaintext passwords are never stored in the database.
2. **Multi-Account / Profile Switcher**:
   * Users can register multiple profiles on the same device.
   * Win history (*Wins*), loss history (*Losses*), and levels are stored in the local Room database (`CardDatabase`).

---

## 🌐 2. Multiplayer Rules & Device Isolation

### A. Prohibition of Accounts from the Same Device
* Each registered account is marked with a unique **Device ID** (`originDeviceId`).
* **Hotseat / Multiplayer Constraint**: Accounts created on the same physical device **cannot** play against each other (`BLOCKED (Same Device)`). This prevents cheating or manipulation of local scores.
