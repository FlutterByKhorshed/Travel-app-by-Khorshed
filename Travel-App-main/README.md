# Travel App 🌍✈️

A beautiful Flutter travel application that showcases top travel destinations around the world with an elegant user interface and social media-like features.

## Features

- **Top Places Gallery**: Browse through stunning destinations including Bali, Bangladesh, Dubai, India, Maldives, and Malaysia
- **Social Feed**: Travel community posts with user profiles, location tags, and engagement features
- **Search Functionality**: Find your next travel destination with an integrated search bar
- **Responsive Design**: Optimized for both mobile and tablet devices
- **Custom Typography**: Beautiful Lato font family integration
- **Material Design**: Clean and modern UI following Material Design principles

## Screenshots

The app includes beautiful imagery of popular travel destinations:
- Bali, Indonesia
- Bangladesh landscapes
- Dubai skyline
- Indian destinations
- Maldives paradise
- Malaysian attractions

## Project Structure

```
lib/
├── main.dart              # App entry point
├── pages/
│   ├── home_page.dart     # Social feed and search functionality
│   └── top_places.dart    # Gallery of travel destinations
└── widgets/
    └── image_dec.dart     # Reusable image card component

assets/
├── fonts/                 # Lato font family (10 variants)
└── images/               # Travel destination images and icons
```

## Technical Details

- **Framework**: Flutter 3.6.0+
- **Language**: Dart
- **UI Components**: Material Design widgets
- **Typography**: Lato font family
- **Assets**: High-quality travel images and custom icons
- **Platforms**: Android, iOS, Web

## Dependencies

```yaml
dependencies:
  flutter:
    sdk: flutter
  cupertino_icons: ^1.0.2

dev_dependencies:
  flutter_test:
    sdk: flutter
  flutter_lints: ^5.0.0
```

## Getting Started

### Prerequisites

- Flutter SDK (3.6.0 or higher)
- Dart SDK
- Android Studio / VS Code
- Android/iOS emulator or physical device

### Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd Travel-App-main
   ```

2. **Install dependencies**
   ```bash
   flutter pub get
   ```

3. **Run the app**
   ```bash
   flutter run
   ```

### Building for Production

**Android APK:**
```bash
flutter build apk --release
```

**iOS:**
```bash
flutter build ios --release
```

**Web:**
```bash
flutter build web
```

## App Architecture

The app follows a simple and clean architecture:

- **main.dart**: Entry point that initializes the MaterialApp
- **TopPlaces**: Main screen displaying travel destinations in a grid layout
- **HomePage**: Social feed with user posts and search functionality
- **ImageDec**: Reusable widget for creating styled image cards

## Key Features Implementation

### Travel Destinations Gallery
- Grid layout showcasing popular destinations
- Custom image cards with overlay titles
- Material elevation for depth effect

### Social Feed
- User profile integration
- Location-based posts
- Like and comment functionality
- Search bar for destinations

### Custom Styling
- Lato font family for consistent typography
- Material Design elevation and shadows
- Responsive layout adapting to screen sizes
- Custom color scheme with blue accent

## Assets

The app includes:
- **10 Lato font variants** for comprehensive typography
- **High-quality destination images** for Bali, Bangladesh, Dubai, India, Maldives, Malaysia
- **Custom icons** and profile images
- **App icons** for all platform requirements

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## License

This project is available for educational and personal use.

## Contact

For questions or suggestions about this travel app, please feel free to reach out!

---

*Built with ❤️ using Flutter*