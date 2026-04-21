# Crypto Withdrawal App

A cross-platform mobile application (iOS & Android) that enables users to withdraw all major cryptocurrencies directly to their bank accounts using only a wallet address. Built with **Expo**, **React Native**, and **TypeScript**, integrated with **MoonPay** for seamless crypto-to-fiat conversion.

## Features

### Core Features
- **Multi-Blockchain Support**: Withdraw from 10+ blockchains (Ethereum, Bitcoin, Solana, Polygon, Arbitrum, Optimism, Cardano, Ripple, Polkadot, Litecoin, and more)
- **100+ Cryptocurrencies**: Support for all major cryptocurrencies including BTC, ETH, USDT, USDC, BNB, SOL, ADA, XRP, DOT, LTC
- **Direct Bank Transfers**: Withdraw directly to bank accounts in 60+ countries
- **Real-time Validation**: Instant wallet address and bank account validation
- **Multi-step Withdrawal Flow**: Intuitive 4-step process with progress tracking
- **Transaction History**: Track all past withdrawals with detailed information
- **Saved Bank Accounts**: Quick access to frequently used bank accounts
- **Fee Transparency**: Clear fee breakdown and final amount calculation

### Security Features
- **Wallet Address Validation**: Support for multiple blockchain formats (EVM, UTXO, SPL, etc.)
- **Bank Account Encryption**: Secure local storage of sensitive bank details
- **HTTPS-Only Communication**: All API calls use encrypted HTTPS
- **KYC/AML Compliance**: Delegated to MoonPay for regulatory compliance
- **User Data Privacy**: Compliant with GDPR and local data protection regulations

### User Experience
- **Responsive Design**: Optimized for all screen sizes
- **Dark Mode Support**: Built-in dark mode compatibility
- **Real-time Feedback**: Validation messages and status updates
- **Error Handling**: Comprehensive error messages and recovery options
- **Offline Support**: Core features work offline with local data persistence

## Technology Stack

| Component | Technology | Version |
| :--- | :--- | :--- |
| **Framework** | Expo & React Native | 54.0.33 / 0.81.5 |
| **Language** | TypeScript | 5.9.2 |
| **Navigation** | Expo Router | 6.0.23 |
| **HTTP Client** | Axios | 1.13.6 |
| **State Management** | React Context API | Native |
| **Local Storage** | AsyncStorage | Latest |
| **UI Components** | Expo Vector Icons | 15.0.3 |
| **WebView** | react-native-webview | 13.16.1 |

## Project Structure

```
crypto-offramp-app/
├── app/                          # Expo Router pages
│   ├── (tabs)/
│   │   ├── index.tsx             # Home/Dashboard screen
│   │   ├── withdraw.tsx          # Withdrawal flow screen
│   │   └── history.tsx           # Transaction history screen
│   └── _layout.tsx               # Root layout with navigation
├── components/                   # Reusable React components
│   ├── WalletInput.tsx           # Wallet address input
│   ├── CurrencySelector.tsx      # Cryptocurrency selection
│   ├── BankDetails.tsx           # Bank account form
│   ├── TransactionReview.tsx     # Review screen
│   └── LoadingSpinner.tsx        # Loading indicator
├── hooks/                        # Custom React hooks
│   ├── useWithdrawal.ts          # Withdrawal logic
│   └── useTransactionHistory.ts  # Transaction history
├── services/                     # API and business logic
│   ├── moonpayService.ts         # MoonPay API integration
│   ├── walletValidator.ts        # Wallet validation
│   ├── bankValidator.ts          # Bank account validation
│   └── storageService.ts         # Local storage management
├── constants/                    # App constants
│   ├── config.ts                 # Configuration
│   └── supportedCryptos.ts       # Supported cryptocurrencies
├── types/                        # TypeScript definitions
│   └── index.ts                  # Type definitions
├── assets/                       # Images and icons
├── package.json                  # Dependencies
└── README.md                     # This file
```

## Installation

### Prerequisites
- Node.js 16+ and npm/yarn
- Expo CLI: `npm install -g expo-cli`
- iOS: Xcode 13+ (for building iOS app)
- Android: Android Studio (for building Android app)

### Setup

1. **Clone the repository**
   ```bash
   cd crypto-offramp-app
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Configure MoonPay API Key**
   - Get your API key from [MoonPay Dashboard](https://dashboard.moonpay.com/api_keys)
   - Create a `.env` file in the root directory:
     ```
     EXPO_PUBLIC_MOONPAY_API_KEY=your_api_key_here
     ```

4. **Start the development server**
   ```bash
   npm start
   ```

5. **Run on your device**
   - **iOS**: Press `i` or run `npm run ios`
   - **Android**: Press `a` or run `npm run android`
   - **Web**: Press `w` or run `npm run web`

## Usage

### Starting a Withdrawal

1. **Open the app** and navigate to the "Withdraw" tab
2. **Step 1 - Wallet Address**: 
   - Select your blockchain
   - Enter your wallet address
   - Address is validated in real-time
3. **Step 2 - Currency Selection**:
   - Search and select cryptocurrency
   - Enter withdrawal amount
   - Amount is validated against min/max limits
4. **Step 3 - Bank Details**:
   - Select country
   - Enter account holder name and bank name
   - Enter country-specific bank details (IBAN, routing number, etc.)
   - Optionally save for future use
5. **Step 4 - Review**:
   - Verify all details
   - Review fee breakdown
   - Confirm to proceed with MoonPay

### Viewing Transaction History

1. Navigate to the "History" tab
2. Filter transactions by status (All, Completed, Pending, Failed)
3. Tap a transaction to view detailed information
4. Retry failed transactions or delete records

### Managing Bank Accounts

- Save frequently used bank accounts for faster withdrawals
- Access saved accounts from the bank details form
- Delete saved accounts when no longer needed

## API Integration

### MoonPay Integration

The app integrates with MoonPay's off-ramp API for crypto-to-fiat conversion:

```typescript
// Example: Create a withdrawal
const moonpay = getMoonPayInstance();
const result = await moonpay.createTransaction(
  walletAddress,
  'ETH',
  'USD',
  1.5
);
```

### Supported Cryptocurrencies

- **Bitcoin (BTC)**: Bitcoin network
- **Ethereum (ETH)**: Ethereum, Arbitrum, Optimism, Polygon
- **Tether (USDT)**: Ethereum, TRON, Polygon, Arbitrum, Optimism
- **USD Coin (USDC)**: Ethereum, Polygon, Arbitrum, Optimism, Solana
- **Binance Coin (BNB)**: BSC, Ethereum
- **Solana (SOL)**: Solana network
- **Cardano (ADA)**: Cardano network
- **Ripple (XRP)**: Ripple network
- **Polkadot (DOT)**: Polkadot network
- **Litecoin (LTC)**: Litecoin network
- **And 90+ more...**

### Supported Countries

The app supports withdrawals to 60+ countries including:
- United States, United Kingdom, Canada, Australia
- Germany, France, Italy, Spain, Netherlands, Belgium
- Sweden, Norway, Denmark, Finland, Poland
- And many more...

## Wallet Address Formats

### Supported Blockchain Formats

| Blockchain | Format | Example |
| :--- | :--- | :--- |
| **Bitcoin** | P2PKH (1...), P2SH (3...), Bech32 (bc1...) | 1A1z7agoat... |
| **Ethereum** | 0x + 40 hex chars | 0x742d35Cc... |
| **Solana** | Base58 (44 chars) | 9B5X3... |
| **Cardano** | addr1 + 99 chars | addr1qy2... |
| **Ripple** | r + 24-33 chars | rN7n7otQDd... |
| **Polkadot** | 1 + 46-47 chars | 1YKQQ... |
| **Litecoin** | L..., M..., ltc1... | LcnEr... |
| **TRON** | T + 33 chars | TR7NHq... |

## Bank Account Formats

### Supported Bank Account Types

| Country | Format | Example |
| :--- | :--- | :--- |
| **US** | Routing + Account | Routing: 123456789, Account: 12345678 |
| **UK** | Sort Code + Account | Sort: 20-00-00, Account: 12345678 |
| **SEPA (EU)** | IBAN | DE89370400440532013000 |

## Error Handling

The app includes comprehensive error handling:

- **Wallet Validation Errors**: Clear messages for invalid addresses
- **Bank Account Errors**: Specific validation errors for each field
- **Network Errors**: Automatic retry with exponential backoff
- **API Errors**: User-friendly error messages with recovery options
- **Transaction Failures**: Ability to retry failed transactions

## Local Storage

The app stores the following data locally:

- **Transactions**: Complete transaction history
- **Saved Bank Accounts**: Frequently used bank accounts
- **User Preferences**: App settings and preferences
- **Last Withdrawal**: Quick access to last withdrawal details

All sensitive data is encrypted before storage.

## Security Considerations

1. **Never share your private keys**: The app only requires wallet addresses
2. **Verify addresses carefully**: Always double-check wallet addresses
3. **Use trusted networks**: Only use the app on secure networks
4. **Keep app updated**: Always use the latest version for security patches
5. **Enable device security**: Use PIN/biometric authentication on your device

## Development

### Running Tests

```bash
npm test
```

### Building for Production

#### iOS
```bash
eas build --platform ios
```

#### Android
```bash
eas build --platform android
```

### Code Quality

```bash
npm run lint
```

## Environment Variables

Create a `.env` file with the following variables:

```
# MoonPay API Configuration
EXPO_PUBLIC_MOONPAY_API_KEY=your_api_key_here

# Optional: Custom API endpoints
EXPO_PUBLIC_API_URL=https://api.example.com
EXPO_PUBLIC_MOONPAY_URL=https://api.moonpay.com/v3
```

## Troubleshooting

### Common Issues

**Q: Wallet address validation fails**
- A: Ensure you've selected the correct blockchain for your wallet
- Make sure the address format matches the blockchain requirements

**Q: Bank account validation fails**
- A: Check that you've entered the correct country
- Verify IBAN or account number format for your country
- Ensure account holder name matches your bank records

**Q: Transaction stuck in pending**
- A: Check your internet connection
- Wait 24-48 hours for the transaction to complete
- Contact MoonPay support if it persists

**Q: Can't save bank account**
- A: Ensure all required fields are filled correctly
- Try clearing app cache and restarting
- Check device storage space

## Support

For support and questions:

- **Documentation**: See [APP_ARCHITECTURE.md](./APP_ARCHITECTURE.md)
- **MoonPay Docs**: https://docs.moonpay.com
- **GitHub Issues**: Report bugs and feature requests
- **Email Support**: support@example.com

## License

This project is licensed under the MIT License - see the LICENSE file for details.

## Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## Roadmap

### Version 1.1 (Q2 2026)
- [ ] Biometric authentication (fingerprint/face ID)
- [ ] Push notifications for transaction updates
- [ ] Multi-language support
- [ ] Advanced transaction filters and search

### Version 1.2 (Q3 2026)
- [ ] Portfolio tracking
- [ ] Real-time market prices
- [ ] Staking integration
- [ ] Advanced analytics

### Version 2.0 (Q4 2026)
- [ ] Web application
- [ ] Desktop applications (Windows/Mac)
- [ ] Advanced trading features
- [ ] API for third-party integrations

## Changelog

### Version 1.0.0 (March 2026)
- Initial release
- Support for 100+ cryptocurrencies
- Multi-blockchain support
- Bank transfer integration with MoonPay
- Transaction history tracking
- Saved bank accounts
- Real-time validation

## Acknowledgments

- **Expo** for the amazing React Native framework
- **MoonPay** for the crypto-to-fiat API
- **React Native** community for excellent libraries
- All contributors and testers

## Disclaimer

This application is provided "as is" without warranty. Users are responsible for:
- Verifying wallet addresses and bank account details
- Understanding transaction fees and exchange rates
- Complying with local regulations regarding cryptocurrency
- Protecting their device and account security

Always double-check addresses before confirming transactions.

---

**Made with ❤️ by Manus AI**

For more information, visit [https://manus.im](https://manus.im)
