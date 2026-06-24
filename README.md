# Mobile App - React Native

A complete React Native mobile application with navigation, screens, and reusable components.

## 📱 Features

- ✅ Cross-platform (iOS & Android)
- ✅ React Navigation with Stack Navigator
- ✅ Multiple screens (Home, Details, Profile)
- ✅ Reusable components (Button, Card)
- ✅ Modern UI with custom styling
- ✅ State management with React Hooks
- ✅ Form inputs and user interactions
- ✅ Responsive design

## 🚀 Getting Started

### Prerequisites

Before running this app, make sure you have the following installed:

- **Node.js** (v14 or higher) - [Download](https://nodejs.org/)
- **npm** or **yarn** package manager
- **Expo CLI** (will be installed with dependencies)

For iOS development:
- **Xcode** (Mac only)

For Android development:
- **Android Studio** with Android SDK

### Installation

1. **Navigate to the project directory:**
   ```bash
   cd MobileApp
   ```

2. **Install dependencies:**
   ```bash
   npm install
   ```
   or
   ```bash
   yarn install
   ```

### Running the App

#### Using Expo Go (Easiest Method)

1. **Start the development server:**
   ```bash
   npm start
   ```
   or
   ```bash
   npx expo start
   ```

2. **Run on your device:**
   - Install **Expo Go** app on your iOS or Android device
   - Scan the QR code shown in the terminal or browser
   - The app will load on your device

#### Using Emulator/Simulator

**For Android:**
```bash
npm run android
```

**For iOS (Mac only):**
```bash
npm run ios
```

**For Web:**
```bash
npm run web
```

## 📁 Project Structure

```
MobileApp/
├── App.js                      # Main app entry point with navigation
├── package.json                # Dependencies and scripts
├── app.json                    # Expo configuration
├── babel.config.js             # Babel configuration
├── .gitignore                  # Git ignore rules
├── README.md                   # This file
│
├── src/
│   ├── screens/               # Screen components
│   │   ├── HomeScreen.js      # Home screen with input and buttons
│   │   ├── DetailsScreen.js   # Details screen with features
│   │   └── ProfileScreen.js   # Profile screen with settings
│   │
│   ├── components/            # Reusable components
│   │   ├── Button.js          # Custom button component
│   │   └── Card.js            # Card container component
│   │
│   ├── navigation/            # Navigation configuration (if needed)
│   └── styles/                # Global styles (if needed)
│
└── assets/                    # Images, fonts, etc. (create as needed)
```

## 🎨 Screens

### Home Screen
- Welcome message and app introduction
- Text input with real-time greeting
- Navigation buttons to other screens
- Feature list display

### Details Screen
- Feature cards with icons
- Statistics display
- Navigation between screens
- Back button functionality

### Profile Screen
- User profile information
- Settings with toggle switches
- Menu items list
- Logout functionality

## 🔧 Customization

### Changing Colors

Edit the color values in the StyleSheet sections of each component:

```javascript
// Primary color
backgroundColor: '#6200ee'

// Secondary color
backgroundColor: '#03dac6'
```

### Adding New Screens

1. Create a new file in `src/screens/`
2. Import and add it to the Stack Navigator in `App.js`:

```javascript
<Stack.Screen 
  name="NewScreen" 
  component={NewScreen}
  options={{ title: 'New Screen' }}
/>
```

### Using Custom Components

Import and use the reusable components:

```javascript
import Button from './src/components/Button';
import Card from './src/components/Card';

// In your component
<Card title="My Card">
  <Text>Card content here</Text>
</Card>

<Button 
  title="Click Me" 
  onPress={() => console.log('Pressed')}
  variant="primary"
/>
```

## 📦 Dependencies

- **expo**: Framework for React Native
- **react**: JavaScript library for UI
- **react-native**: Mobile app framework
- **@react-navigation/native**: Navigation library
- **@react-navigation/stack**: Stack navigator
- **react-native-screens**: Native screen components
- **react-native-safe-area-context**: Safe area handling
- **react-native-gesture-handler**: Gesture handling

## 🛠️ Available Scripts

- `npm start` - Start the Expo development server
- `npm run android` - Run on Android emulator/device
- `npm run ios` - Run on iOS simulator/device (Mac only)
- `npm run web` - Run in web browser

## 📱 Testing on Physical Device

1. Install **Expo Go** from App Store (iOS) or Play Store (Android)
2. Make sure your phone and computer are on the same WiFi network
3. Run `npm start` in the project directory
4. Scan the QR code with:
   - **iOS**: Camera app
   - **Android**: Expo Go app

## 🐛 Troubleshooting

### Port already in use
```bash
# Kill the process using port 19000
npx kill-port 19000
```

### Clear cache
```bash
npx expo start -c
```

### Reset dependencies
```bash
rm -rf node_modules
npm install
```

## 📚 Learn More

- [React Native Documentation](https://reactnative.dev/)
- [Expo Documentation](https://docs.expo.dev/)
- [React Navigation](https://reactnavigation.org/)
- [React Hooks](https://react.dev/reference/react)

## 🤝 Contributing

Feel free to fork this project and customize it for your needs!

## 📄 License

This project is open source and available under the MIT License.

## 👨‍💻 Author

Created as a starter template for React Native mobile app development.

---

**Happy Coding! 🚀**