# ServiceFlex

An Android app that connects customers with local service providers. Customers can find providers, book services and chat with them, while providers manage their bookings and work profile.

Group project for WIA2007 Mobile Application Development, Faculty of Computer Science and Information Technology, Universiti Malaya. Forked from [d33ppo/ServiceFlexApp](https://github.com/d33ppo/ServiceFlexApp).

## Features

**Accounts**
- Sign up as a customer or a service provider
- Login and forgot password with Firebase Authentication
- Two-step registration for providers

**Customers**
- Browse service providers and make bookings
- Track upcoming and completed bookings
- In-app messaging with providers
- E-wallet and payment history

**Service providers**
- View and manage incoming and completed bookings
- In-app messaging with customers
- Update their work profile
- E-wallet with transfer to bank account and transaction history

**Notifications:** push notifications with Firebase Cloud Messaging

## Tech

Java, Android SDK (min SDK 24, target SDK 34), Firebase Authentication, Cloud Firestore, Realtime Database, Cloud Messaging, Gradle

## How to run

1. Open the project in Android Studio.
2. Use your own Firebase project: replace `app/google-services.json` with the file from your Firebase console.
3. Run on an emulator or a device with Android 7.0 or later.
