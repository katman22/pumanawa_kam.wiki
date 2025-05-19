## 🛠️ Build & Release Process

This page documents how we build, test, and release the Aura Weather app using Expo and EAS (Expo Application Services).

### 📦 Build Profiles

Profile | Purpose | Notes
------- | ------- | -----
preview | Internal testing | Uses test ads and test tokens
production | Public release build | Uses live AdMob IDs and secure tokens

JWT information is held in eas config. We also use SecureStore through Expo where possible. There were some issues reading token on load from SecureStore so the JWT is added on build. It IS possible for a decompile to show keys. Security side if we do get additional / excessive traffic a change to the key is a config item on the server. This means we have a quick response if there are security concerns.


### 🔧 Build Commands
🧪 Internal Testing

`eas build -p android --profile preview`

1. Uses preview settings in eas.json
1. Good for internal or closed testing.
1. AdMob test unit IDs active.

📁 eas.json

***

`{
  "cli": {
    "version": ">= 3.0.0"
  },
  "build": {
    "preview": {
      "developmentClient": false,
      "distribution": "internal",
      "android": {
        "autoIncrement": true
      },
      "env": {
        "API_JWT_TOKEN": "your_test_jwt_token"
      }
    },
    "production": {
      "developmentClient": false,
      "distribution": "store",
      "android": {
        "autoIncrement": true
      },
      "env": {
        "API_JWT_TOKEN": "your_prod_jwt_token"
      }
    }
  }
}
`
**Note:** A physical device I.E. phone in hand; is preferred to test. Once a server is booted developer can `npx expo start` and use phone camera to scan QR and receive latest build from local development server. Admob creates issues with native react components and will fail builds if ran from typical npx expo start I.E. not a development build.

### 📤 Uploading to Google Play
After build completes:

* Download the .aab file from Expo
* Go to Google Play Console
* Upload the .aab under the appropriate track:
* Internal testing
* Closed testing
* Production

Going through Play Console and troubleshooting configuration is an entirely different WIKI. :-)

### ✅ Version Management
* Version codes auto-increment with each EAS build
* You can confirm version change in terminal output or on Play Console
* Optional: manually bump version name in app.config.js if needed



