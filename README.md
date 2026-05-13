# 🔧 Flutter AI Integrated Application

Aplikasi Flutter untuk **Hardware Diagnostic berbasis AI**. Menggunakan **Groq AI API** untuk analisis real-time kesehatan perangkat Anda.

## ✨ Fitur Utama

- 🤖 **AI-Powered Diagnosis** - Analisis hardware menggunakan Groq LLaMA 3.1
- 📊 **Real-time Monitoring** - Monitor suhu, aktivitas, dan kondisi perangkat
- 💾 **Firebase Integration** - Simpan history diagnosis ke cloud
- 🌍 **Multi-Platform** - Support Android, iOS, Web, Windows, Linux, macOS
- 🇮🇩 **Bahasa Indonesia** - UI dan AI response dalam Bahasa Indonesia

---

## 📋 System Requirements

Sebelum memulai, pastikan sudah install:

### **Windows/Mac/Linux:**
- **Flutter SDK** (v3.11.1+)
  - Download: https://flutter.dev/docs/get-started/install
  - Verify: `flutter --version`

- **Dart SDK** (included with Flutter)
  - Verify: `dart --version`

- **Git** (untuk version control)
  - Download: https://git-scm.com/download

### **Android Development (optional):**
- Android Studio atau Android SDK
- Emulator atau physical device

### **iOS Development (Mac only, optional):**
- Xcode
- CocoaPods

---

## 🚀 Installation & Setup

### **Step 1: Project Location**
```
c:\Users\Carmello\flutter_application_ai_integrated
```

### **Step 2: Setup Groq API Key** ⭐ PENTING

#### **2a. Daftar Groq Account**
1. Buka: https://console.groq.com/signup
2. Isi email, password, dan verifikasi email

#### **2b. Generate API Key**
1. Login ke: https://console.groq.com
2. Menu → **API Keys**
3. Klik **Create New API Key**
4. Beri nama: `flutter-app`
5. **COPY** API key (format: `gsk_...`)

#### **2c. Setup .env File**
1. Buka file `.env` di project root
2. Replace placeholder:
   ```
   GROQ_API_KEY=gsk_YOUR_ACTUAL_KEY_HERE
   ```

3. **JANGAN** commit `.env` ke Git (sudah di `.gitignore`)

### **Step 3: Setup Firebase (optional)**

Jika ingin simpan data ke cloud:

1. Buka: https://console.firebase.google.com
2. Create project → `flutter-app-ai`
3. Enable Firestore Database
4. Download `google-services.json` → place ke `android/app/`

### **Step 4: Install Dependencies**
```bash
cd c:\Users\Carmello\flutter_application_ai_integrated
flutter pub get
```

### **Step 5: Verify Setup**
```bash
flutter doctor
```

---

## ▶️ How to Run App

### **Quick Start (Windows/Mac/Linux):**

#### **1. Terminal:**
```bash
cd c:\Users\Carmello\flutter_application_ai_integrated
flutter run
```

#### **2. VS Code:**
- Open folder project
- Press `F5` → Select device
- App launch otomatis

#### **3. Android Device (USB):**
```bash
# Connect device via USB
adb devices  # Verify connection

# Run app
flutter run
```

#### **4. Web Browser:**
```bash
flutter run -d chrome
# atau firefox, edge, safari
```

#### **5. Build APK (Production):**
```bash
flutter build apk --release
# Output: build/app/outputs/flutter-app/app-release.apk
```

---

## 📱 How to Use App

### **AI Diagnostic Screen:**

1. **Input Data:**
   - **Perangkat**: Nama device (Lenovo LOQ 15IRX9, dll)
   - **Suhu**: Temperature dalam °C
   - **Aktivitas**: Gaming, Coding, Browsing, dll
   - **Keluhan**: Panas, Lemot, Bising, dll

2. **Submit:**
   - Klik **Refresh Analisis**
   - Tunggu ~1-2 detik untuk respons

3. **Hasil:**
   ```
   Status: Normal/Warning/Critical
   Diagnosis: [Penjelasan teknis]
   Action Plan: [Solusi yang disarankan]
   ```

4. **History:**
   - Lihat di tab **Feed**
   - Data tersimpan di Firestore

---

## 🛠️ Project Structure

```
flutter_application_ai_integrated/
├── lib/
│   ├── main.dart
│   ├── models/
│   │   └── device_log.dart
│   ├── screens/
│   │   ├── ai_diagnostic_screen.dart
│   │   ├── health_feed_screen.dart
│   │   └── report_issue_screen.dart
│   └── services/
│       ├── ai_service.dart          # Groq API integration
│       └── firestore_service.dart    # Firebase
├── android/
├── ios/
├── web/
├── .env                    # API Keys (jangan commit!)
├── pubspec.yaml           # Dependencies
└── README.md              # Dokumentasi
```

---

## 🔧 Configuration

### **Change AI Model**

Edit `lib/services/ai_service.dart`:

```dart
static const String model = 'llama-3.1-8b-instant';
```

**Available Models:**
- `llama-3.1-8b-instant` ⚡ (Recommended - cepat)
- `llama-3.1-70b-versatile` (Lebih akurat, sedikit lambat)
- `gemma-2-9b-it` (Instruction specialist)

### **API Rate Limits**

Groq Free Tier: **30 requests/minute**

---

## 🐛 Troubleshooting

| Error | Solusi |
|-------|--------|
| "API Key belum dikonfigurasi" | Pastikan `.env` ada dan `GROQ_API_KEY` terisi |
| "Tidak dapat terhubung ke Groq" | Check internet, verify API key di console.groq.com |
| "Model tidak tersedia" | Update model di `ai_service.dart` ke yang terbaru |
| "Command not found: flutter" | Add Flutter ke PATH environment variable |
| "Pub get failed" | Jalankan `flutter pub upgrade` |

---

## 📚 Resources

- **Flutter**: https://flutter.dev
- **Dart**: https://dart.dev
- **Groq API**: https://console.groq.com/docs
- **Firebase**: https://firebase.google.com

---

## 🚀 Development Tips

**Hot Reload** (Fast Development):
```bash
flutter run
# Press 'r' untuk reload, 'R' untuk restart
```

**Debug Mode:**
```bash
flutter run -v  # Verbose logging
```

**Release Build:**
```bash
flutter build apk --release
flutter build ios --release
flutter build web --release
```

---

## 📝 Changelog

**v1.0.0** (May 2026)
- ✅ Groq AI integration
- ✅ Firebase integration
- ✅ Multi-platform support
- ✅ Hardware diagnostic feature

---

## 📄 License

Student project. Free untuk educational purpose.

---

**Happy Coding! 🚀**
