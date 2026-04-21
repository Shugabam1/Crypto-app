# Setup Guide - Crypto Withdrawal App

This guide will help you set up and configure the Crypto Withdrawal App for development and production.

## Prerequisites

Before you start, ensure you have the following installed:

- **Node.js**: Version 16 or higher
- **npm** or **yarn**: Package manager
- **Expo CLI**: `npm install -g expo-cli`
- **Git**: For version control
- **Code Editor**: VS Code, WebStorm, or similar

For iOS development:
- **Xcode**: Version 13 or higher
- **CocoaPods**: `sudo gem install cocoapods`

For Android development:
- **Android Studio**: Latest version
- **Java Development Kit (JDK)**: Version 11 or higher

## Step 1: Clone and Install

```bash
# Clone the repository
git clone https://github.com/yourusername/crypto-offramp-app.git
cd crypto-offramp-app

# Install dependencies
npm install

# Or using yarn
yarn install
```

## Step 2: MoonPay Setup

### Get Your API Key

1. Visit [MoonPay Dashboard](https://dashboard.moonpay.com)
2. Sign up or log in to your account
3. Navigate to **API Keys** section
4. Create a new API key for development
5. Copy your API key

### Configure Environment Variables

1. Create a `.env` file in the root directory:

```bash
touch .env
```

2. Add your MoonPay API key:

```
EXPO_PUBLIC_MOONPAY_API_KEY=your_moonpay_api_key_here
```

3. (Optional) Add custom endpoints:

```
EXPO_PUBLIC_MOONPAY_URL=https://api.moonpay.com/v3
EXPO_PUBLIC_APP_NAME=Crypto Withdrawal
```

**Important**: Never commit your `.env` file to version control. Add it to `.gitignore`:

```bash
echo ".env" >> .gitignore
```

## Step 3: Start Development Server

### Using Expo CLI

```bash
# Start the development server
npm start

# Or using yarn
yarn start
```

You should see a QR code in the terminal. You can now:

- **iOS**: Press `i` to open in iOS Simulator
- **Android**: Press `a` to open in Android Emulator
- **Web**: Press `w` to open in web browser
- **Expo Go**: Scan the QR code with Expo Go app on your device

### Using Expo Go (Easiest)

1. Install **Expo Go** app on your iOS or Android device
2. Run `npm start`
3. Scan the QR code with your device camera
4. Open the link in Expo Go

## Step 4: Development Workflow

### Hot Reload

The app supports hot reload. Any changes you make to the code will automatically reload in the app.

### File Structure

- **app/**: Screens and navigation
- **components/**: Reusable UI components
- **hooks/**: Custom React hooks
- **services/**: API and business logic
- **constants/**: Configuration and constants
- **types/**: TypeScript type definitions

### Making Changes

1. Edit files in the `app/`, `components/`, or `services/` directories
2. Save the file
3. The app will hot reload automatically
4. Test your changes in the simulator/device

## Step 5: Testing

### Test on Different Devices

#### iOS Simulator

```bash
npm run ios
```

#### Android Emulator

```bash
npm run android
```

#### Web Browser

```bash
npm run web
```

### Test Different Screen Sizes

Use the device selector in Expo CLI to test on different screen sizes:

- iPhone SE
- iPhone 12 Pro
- iPhone 14 Pro Max
- Pixel 4
- Pixel 6 Pro
- iPad Air

## Step 6: Build for Production

### iOS Build

```bash
# Build for iOS
eas build --platform ios

# Build and submit to App Store
eas build --platform ios --auto-submit
```

### Android Build

```bash
# Build for Android
eas build --platform android

# Build for Google Play Store
eas build --platform android --auto-submit
```

### Web Build

```bash
# Build for web
npm run build
```

## Step 7: Configuration

### API Configuration

Edit `constants/config.ts` to configure:

- MoonPay API endpoint
- Default fiat currency
- Transaction limits
- Fee percentage
- Supported countries

### Supported Cryptocurrencies

Edit `constants/supportedCryptos.ts` to:

- Add or remove cryptocurrencies
- Modify min/max amounts
- Update blockchain networks

### App Settings

Edit `constants/config.ts` to configure:

- App name and version
- API timeout
- Cache duration
- Feature flags
- Error messages

## Step 8: Testing MoonPay Integration

### Test Wallet Addresses

Use these test addresses to validate the wallet validator:

**Bitcoin (Testnet)**
```
tb1qw508d6qejxtdg4y5r3zarvary0c5xw7kxpjzsx
```

**Ethereum (Testnet)**
```
0x742d35Cc6634C0532925a3b844Bc9e7595f42bE
```

**Solana (Testnet)**
```
9B5X3gkjG2awXvXtuFQx8KwE6kJjQvtU4E5yq6Ys4Qe
```

### Test Bank Accounts

Use these test bank accounts:

**US (Test)**
```
Routing: 021000021
Account: 123456789
```

**UK (Test)**
```
Sort Code: 20-00-00
Account: 12345678
```

**SEPA (Test)**
```
IBAN: DE89370400440532013000
```

## Step 9: Debugging

### Enable Debug Logging

Add this to `constants/config.ts`:

```typescript
export const LOGGING_CONFIG = {
  ENABLED: true,
  LEVEL: 'debug',
  PERSIST_LOGS: true,
};
```

### View Logs

```bash
# View Expo CLI logs
npm start -- --clear

# View device logs
eas device:list
```

### React DevTools

```bash
# Install React DevTools
npm install -g react-devtools

# Start React DevTools
react-devtools
```

## Step 10: Deployment

### Prepare for Release

1. Update version in `package.json`
2. Update `CHANGELOG.md`
3. Create a git tag: `git tag v1.0.0`
4. Push to GitHub: `git push origin v1.0.0`

### Submit to App Stores

#### Apple App Store

1. Create an Apple Developer account
2. Create an App ID
3. Create a provisioning profile
4. Build and submit:

```bash
eas build --platform ios --auto-submit
```

#### Google Play Store

1. Create a Google Play Developer account
2. Create an app
3. Generate a signing key
4. Build and submit:

```bash
eas build --platform android --auto-submit
```

## Troubleshooting

### Port Already in Use

If port 8081 is already in use:

```bash
# Kill the process using the port
lsof -ti:8081 | xargs kill -9

# Or use a different port
npm start -- --port 8082
```

### Dependencies Issues

```bash
# Clear npm cache
npm cache clean --force

# Reinstall dependencies
rm -rf node_modules package-lock.json
npm install
```

### Expo Issues

```bash
# Clear Expo cache
expo start --clear

# Reset Expo
expo start --reset-cache
```

### Build Failures

```bash
# Clean build
eas build --platform ios --clear-cache

# Or for Android
eas build --platform android --clear-cache
```

## Environment Setup for Different Platforms

### macOS

```bash
# Install Homebrew
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Install Node.js
brew install node

# Install Expo CLI
npm install -g expo-cli

# Install Xcode Command Line Tools
xcode-select --install
```

### Windows

1. Download and install [Node.js](https://nodejs.org/)
2. Install Expo CLI: `npm install -g expo-cli`
3. Install [Android Studio](https://developer.android.com/studio)
4. Set ANDROID_HOME environment variable

### Linux

```bash
# Install Node.js
curl -fsSL https://deb.nodesource.com/setup_16.x | sudo -E bash -
sudo apt-get install -y nodejs

# Install Expo CLI
npm install -g expo-cli

# Install Android SDK tools
sudo apt-get install android-sdk
```

## Next Steps

1. Read [APP_ARCHITECTURE.md](./APP_ARCHITECTURE.md) for architecture details
2. Review [README.md](./README.md) for feature documentation
3. Check [MoonPay Documentation](https://docs.moonpay.com)
4. Start developing!

## Support

For issues or questions:

- Check the [Troubleshooting](#troubleshooting) section
- Review [Expo Documentation](https://docs.expo.dev)
- Check [MoonPay Support](https://support.moonpay.com)
- Open an issue on GitHub

## Additional Resources

- [Expo Documentation](https://docs.expo.dev)
- [React Native Documentation](https://reactnative.dev)
- [TypeScript Documentation](https://www.typescriptlang.org)
- [MoonPay API Documentation](https://docs.moonpay.com)
- [React Hooks Documentation](https://react.dev/reference/react)

---

Happy coding! 🚀
