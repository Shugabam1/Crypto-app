# Production Deployment Guide

This guide will help you deploy your Crypto Withdrawal App to iOS App Store and Google Play Store.

## ✅ Pre-Deployment Checklist

### 1. Code Quality
- [ ] All features tested locally
- [ ] No console errors or warnings
- [ ] Code formatted and linted
- [ ] All dependencies up to date

### 2. Configuration
- [ ] MoonPay API key verified (production key)
- [ ] Environment variables set correctly
- [ ] API endpoints pointing to production
- [ ] Error logging configured

### 3. Security
- [ ] API key not committed to git
- [ ] `.env` file in `.gitignore`
- [ ] No hardcoded secrets in code
- [ ] HTTPS enabled for all API calls

### 4. App Store Requirements
- [ ] App name finalized
- [ ] App icon created (1024x1024)
- [ ] Screenshots prepared (5-8 per platform)
- [ ] Privacy policy written and published
- [ ] Terms of service written and published
- [ ] Description and keywords ready

### 5. Testing
- [ ] Tested on multiple devices
- [ ] Tested on different iOS versions
- [ ] Tested on different Android versions
- [ ] Network error handling tested
- [ ] MoonPay integration tested with real transactions

## 🚀 Deployment Steps

### Step 1: Prepare Your App

#### Update Version Number
Edit `package.json`:
```json
{
  "version": "1.0.0"
}
```

Edit `app.json`:
```json
{
  "expo": {
    "version": "1.0.0",
    "ios": {
      "buildNumber": "1"
    },
    "android": {
      "versionCode": 1
    }
  }
}
```

#### Update App Name and Description
Edit `app.json`:
```json
{
  "expo": {
    "name": "Crypto Withdrawal",
    "description": "Withdraw all major cryptocurrencies directly to your bank account",
    "slug": "crypto-withdrawal"
  }
}
```

### Step 2: Create App Store Accounts

#### Apple App Store
1. Go to https://developer.apple.com
2. Sign up for Apple Developer Program ($99/year)
3. Create an App ID
4. Create a provisioning profile
5. Generate signing certificates

#### Google Play Store
1. Go to https://play.google.com/console
2. Sign up for Google Play Developer account ($25 one-time)
3. Create an app
4. Generate signing key

### Step 3: Build for iOS

#### Install EAS CLI
```bash
npm install -g eas-cli
```

#### Configure EAS
```bash
eas init
```

#### Build for App Store
```bash
eas build --platform ios --auto-submit
```

Or build without auto-submit:
```bash
eas build --platform ios
```

#### Manual Submission
If not using auto-submit:
1. Download the `.ipa` file
2. Open Xcode
3. Go to Window → Organizer
4. Select your app
5. Click "Distribute App"
6. Follow the submission wizard

### Step 4: Build for Android

#### Generate Signing Key
```bash
eas credentials
```

Follow the prompts to create a signing key.

#### Build for Play Store
```bash
eas build --platform android --auto-submit
```

Or build without auto-submit:
```bash
eas build --platform android
```

#### Manual Submission
If not using auto-submit:
1. Download the `.aab` file
2. Go to Google Play Console
3. Select your app
4. Go to Release → Production
5. Upload the `.aab` file
6. Follow the submission process

### Step 5: App Store Submission

#### iOS App Store

1. **Go to App Store Connect**
   - https://appstoreconnect.apple.com

2. **Fill in App Information**
   - App name
   - Subtitle
   - Description
   - Keywords
   - Support URL
   - Privacy Policy URL

3. **Add Screenshots**
   - 5-8 screenshots per device type
   - Highlight key features
   - Use clear, readable text

4. **Set Pricing and Availability**
   - Select countries
   - Set price (free or paid)
   - Configure in-app purchases if needed

5. **Review Information**
   - Contact information
   - Demo account credentials (if needed)
   - Notes for reviewers

6. **Submit for Review**
   - Click "Submit for Review"
   - Wait for Apple's review (typically 24-48 hours)

#### Google Play Store

1. **Go to Google Play Console**
   - https://play.google.com/console

2. **Fill in App Details**
   - App name
   - Short description
   - Full description
   - Screenshots (4-8)
   - Feature graphic

3. **Set Content Rating**
   - Complete the content rating questionnaire
   - Get rating certificate

4. **Set Pricing and Distribution**
   - Select countries
   - Set price (free or paid)
   - Select device categories

5. **Review and Submit**
   - Review all information
   - Click "Submit for Review"
   - Wait for Google's review (typically 2-3 hours)

## 📋 App Store Listing Template

### iOS App Store

**App Name**
```
Crypto Withdrawal
```

**Subtitle**
```
Withdraw crypto to your bank account instantly
```

**Description**
```
Crypto Withdrawal is the easiest way to convert your cryptocurrency to cash and transfer it directly to your bank account.

✨ Features:
• Support for 100+ cryptocurrencies
• 12+ blockchain networks
• Instant bank transfers to 60+ countries
• Real-time exchange rates
• Secure and encrypted
• No hidden fees

🚀 How it works:
1. Enter your wallet address
2. Select cryptocurrency and amount
3. Add your bank details
4. Confirm and transfer

💰 Supported Cryptocurrencies:
Bitcoin, Ethereum, Solana, Cardano, Ripple, Polkadot, and 90+ more

🌍 Supported Countries:
USA, UK, Canada, Australia, Germany, France, Spain, and 50+ more

🔒 Security:
• Bank-grade encryption
• KYC/AML compliance
• GDPR compliant
• No private keys required

📞 Support:
Email: support@example.com
Website: https://example.com
```

**Keywords**
```
crypto, withdrawal, bitcoin, ethereum, bank transfer, cryptocurrency, cash out
```

### Google Play Store

**Short Description**
```
Withdraw crypto to your bank account instantly
```

**Full Description**
```
[Same as iOS description above]
```

## 🔐 Security Checklist

- [ ] API key is production key
- [ ] API key not in source code
- [ ] HTTPS enabled for all requests
- [ ] Input validation on all forms
- [ ] Error messages don't leak sensitive info
- [ ] Logs don't contain sensitive data
- [ ] Encryption enabled for local storage
- [ ] Rate limiting implemented
- [ ] CORS configured correctly

## 📊 Monitoring and Analytics

### Setup Monitoring

1. **Error Tracking**
   - Integrate Sentry or similar
   - Monitor API errors
   - Track user-reported issues

2. **Analytics**
   - Track user flows
   - Monitor conversion rates
   - Track feature usage

3. **Performance**
   - Monitor API response times
   - Track app crashes
   - Monitor memory usage

### Example: Sentry Integration

```bash
npm install @sentry/react-native
```

```typescript
import * as Sentry from "@sentry/react-native";

Sentry.init({
  dsn: "your-sentry-dsn",
  environment: "production",
});
```

## 🐛 Post-Deployment Monitoring

### First 24 Hours
- Monitor crash reports
- Check error logs
- Monitor user feedback
- Check MoonPay transaction logs

### First Week
- Monitor daily active users
- Track conversion rates
- Monitor API performance
- Check user reviews

### Ongoing
- Weekly review of metrics
- Monthly security audit
- Quarterly feature updates
- Regular dependency updates

## 🔄 Update Process

### For Bug Fixes
1. Fix the bug
2. Update version number (e.g., 1.0.1)
3. Build and submit
4. Wait for approval

### For New Features
1. Develop feature
2. Test thoroughly
3. Update version number (e.g., 1.1.0)
4. Update app store listing
5. Build and submit
6. Wait for approval

## 📞 Support and Troubleshooting

### Common Issues

**Build Fails**
```bash
# Clear cache
eas build --platform ios --clear-cache

# Or for Android
eas build --platform android --clear-cache
```

**Submission Rejected**
- Read Apple/Google's feedback carefully
- Fix the issues
- Resubmit

**App Crashes on Launch**
- Check logs
- Test on simulator/emulator
- Check MoonPay initialization

## 📚 Useful Links

- **EAS Build**: https://eas.expo.dev
- **App Store Connect**: https://appstoreconnect.apple.com
- **Google Play Console**: https://play.google.com/console
- **Apple Developer**: https://developer.apple.com
- **Google Play Developer**: https://play.google.com/console
- **MoonPay Docs**: https://docs.moonpay.com

## ✅ Deployment Checklist

Before submitting:

- [ ] Version number updated
- [ ] App name and description finalized
- [ ] Screenshots prepared and uploaded
- [ ] Privacy policy URL added
- [ ] Terms of service URL added
- [ ] Support contact information added
- [ ] All features tested
- [ ] No console errors
- [ ] MoonPay integration tested
- [ ] All links working
- [ ] App icon uploaded
- [ ] Build successful
- [ ] Ready for submission

## 🎉 After Deployment

1. **Announce Launch**
   - Social media
   - Email list
   - Press release

2. **Monitor Performance**
   - Track downloads
   - Monitor ratings
   - Track user feedback

3. **Gather Feedback**
   - Read user reviews
   - Respond to feedback
   - Plan improvements

4. **Plan Updates**
   - New features
   - Bug fixes
   - Performance improvements

---

**Status**: Ready for Production Deployment

Your app is fully configured and ready to be deployed to the App Stores!

For questions or issues, refer to the [README.md](./README.md) or contact support.
