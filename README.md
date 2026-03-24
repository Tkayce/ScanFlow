# ScanFlow 📱

A high-performance document scanning application built with React Native Expo that transforms standard photos into professional-looking scanned documents. Works entirely within Expo Go with no custom native code required.

## ✨ Features

- **📸 Camera Capture**: Full-screen camera interface with flash and camera flip controls
- **✂️ Document Cropping**: Manual crop/alignment using native image picker
- **🎨 Scan Modes**: Color and Black & White scanning options
- **✨ Magic Filters**: Enhance document readability with automatic filters
- **📄 PDF Generation**: Convert scans to high-quality PDFs
- **☁️ Google Drive Integration**: Direct upload via native share menu
- **📚 Scan History**: Track and manage all your scanned documents
- **⚙️ Comprehensive Settings**: Customize scan preferences, PDF quality, and storage options
- **� Light/Dark Mode**: Toggle between themes with preference persistence
- **🎨 Professional Theme**: Modern teal accent color (#14B8A6) with excellent contrast

## 🚀 Quick Start

### Prerequisites

- Node.js 16+ installed
- Expo Go app on your iOS/Android device ([iOS](https://apps.apple.com/app/expo-go/id982107779) | [Android](https://play.google.com/store/apps/details?id=host.exp.exponent))

### Installation

1. **Install dependencies**

   ```bash
   npm install
   ```

2. **Start the development server**

   ```bash
   npx expo start
   ```

3. **Open in Expo Go**
   - Scan the QR code with your device camera (iOS) or Expo Go app (Android)
   - Or press `i` for iOS simulator / `a` for Android emulator

## 📱 App Structure

### Screens

- **Home**: Dashboard with recent scans and quick actions
- **Camera**: Full-screen camera capture interface
- **History**: Browse and manage all scanned documents
- **Settings**: Configure app preferences and permissions
- **Preview** (Modal): Crop, apply filters, and generate PDFs

### Navigation

4-tab bottom navigation:
```
Home → Camera → History → Settings
         ↓
      Preview (Modal)
```

## 🎯 How to Use

### Scanning a Document

1. **Tap the Camera tab** or "Start Scanning" button on Home
2. **Position the document** in the camera viewfinder
3. **Tap the capture button** (large white circle at bottom)
4. **Review and adjust** the captured image in Preview screen
5. **Select scan mode**: Color or B&W
6. **Apply Magic Filter** to enhance the document (optional)
7. **Generate PDF & Share** to save and upload to Google Drive

### Managing Scans

- **View History**: Switch to History tab to see all scans
- **Search**: Use the search bar to find specific documents
- **Share**: Tap any scan to open share menu
- **Delete**: Tap trash icon on individual scans or use "Select" mode for batch deletion
- **Clear All**: Remove all scans from history (in History tab)

### Configuring Settings

Navigate to Settings tab to customize:

**Appearance**
- Dark Mode toggle (persists across app restarts)

**Scan Preferences**
- Default Scan Mode (Color/B&W)
- Filter Intensity (Low/Medium/High)

**PDF Settings**
- PDF Quality (Low/Medium/High)
- Auto-delete old scans (toggle + days threshold)

**Storage**
- View storage usage and scan count
- Clear all scans or temp cache

**Permissions**
- Check camera and media library status
- Quick link to system settings if denied

## 🛠️ Tech Stack

### Framework
- **Expo SDK 54** - Managed workflow, no custom native code
- **React 19** - Latest React features
- **React Native 0.81** - Cross-platform mobile development
- **TypeScript** - Type safety and better DX

### Navigation
- **React Navigation 7** - Native stack and tab navigators
- **Expo Router 6** - File-based routing foundation
Themeable light/dark mode with teal accent color (#14B8A6)
- Professional color scheme for modern app appearance
### Styling
- **react-native-wind** - Tailwind CSS for React Native with `s` syntax
- Dark mode theme with electric blue (#0EA5E9) accents

### Core Libraries
- **expo-camera** - Camera access and photo capture
- **expo-image-picker** - Native crop/edit interface
- **expo-image-manipulator** - Image processing and filters
- **expo-print** - PDF generation from HTML
- **expo-sharing** - Native share menu integration
- **expo-file-system** - Local file storage management
- **@react-native-async-storage/async-storage** - Persistent app settings

## 📁 Project Structure

```
ScanFlow/
├── app/
│   ├── _layout.tsx           # Root layout with global CSS import
│   └── index.tsx              # Entry point, renders MainNavigator
├── src/
│   ├── navigation/
│   │   ├── TabNavigator.tsx  # Bottom tab navigation
│   │   └── MainNavigator.tsx # Root stack navigation
│   ├── screens/
│   │   ├── HomeScreen.tsx
│   │   ├── CameraScreen.tsx
│   │   ├── HistoryScreen.tsx
│   │   ├── SettingsScreen.tsx
│   │   └── PreviewScreen.tsx
│   ├── hooks/
│   │   └── usePermissions.ts # Camera/media permissions hook
│   ├── utils/
│   │   ├── imageFilters.ts   # Scan filter algorithms
│   │   ├── pdfGenerator.ts   # PDF creation logic
│   │   ├── scanStorage.ts    # Scan CRUD operations
│   │   ├── settingsStorage.ts # App settings persistence
│   │   ├── storageManager.ts # Storage calculations
│   │   └── cleanupScans.ts   # Auto-delete old scans
│   ├── types/
│   │   ├── navigation.ts     # Navigation type definitions
│   │   └── scan.ts           # Scan data types
│   └── constants/
│       └── storage.ts        # Storage keys and defaults
├── global.css                # NativeWind styles
├── metro.config.js           # Metro bundler config
├── app.json                  # Expo app configuration
└── package.json              # Dependencies

```

## ⚙️ Configuration

### Styling with react-native-wind

Uses the `s` template literal syntax:

```tsx
<View style={s`flex-1 bg-gray-950`}>
  <Text style={s`text-white text-xl font-bold`}>Hello</Text>
</View>
```

### Environment Variables

No environment variables required - all configuration is in `app.json` and user settings.

### Permissions

Auto-requested on first use:
- **Camera**: Required for document capture
- **Media Library**: Required for crop/edit functionality

## 🐛 Troubleshooting

### Camera Not Working
- Ensure permissions are granted in device Settings
- Check Settings tab for permission status
- On iOS simulator, camera is not available (use real device)

### TypeScript Errors on Import
- Run `npx expo start --clear` to clear Metro cache
- Restart TypeScript server in VS Code: Cmd/Ctrl+Shift+P → "TypeScript: Restart TS Server"

### PDF Generation Fails
- Check available storage space (requires ~50MB minimum)
- Ensure scans directory exists (auto-created on app start)
- Try reducing PDF quality in Settings

### Scans Not Persisting
- Check AsyncStorage is working: restart app
- Verify file paths in scan history
- Use "Clear Cache" in Settings to clean orphaned files

## 📝 Development

### Running Tests
```bash
npm test
```

### Type Checking
```bash
npx tsc --noEmit
```

### Linting
```bash
npm run lint
```

### Building
```bash
# iOS
npx expo build:ios

# Android
npx expo build:android
```

## 🚢 Deployment

### Expo Go (Development)
App is fully functional in Expo Go - no build required for testing.

### Standalone Builds
For production deployment:
```bash
eas build --platform all
```

Requires Expo Application Services (EAS) account.

## 📄 License

MIT

## 🙏 Acknowledgments

Built with Expo SDK and powered by:
- react-native-wind for styling
- Expo's excellent managed libraries
- React Navigation for seamless navigation

---

Made with ❤️ using Expo

