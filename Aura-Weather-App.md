# Aura Weather
## What’s new
Initial Release. Index page with location search options. Full forecast available along with satellite imagery. Features in app include; tap to zoom, add recent searches, find location, hourly forecast, update forecast on demand.

### Features:

* Current and 7-day weather forecasts
* Interactive radar map
* Location-based conditions
* Fast, lightweight design
* Powered by trusted sources like NOAA

Aura Weather is ideal for skiers, hikers, travelers, and anyone who needs weather without distraction.
## Android ScreenShots

<img src="https://github.com/user-attachments/assets/2ea980a5-5050-416c-9f29-fdc0f53d078d" alt="Screenshot" width="200"/>
<img src="https://github.com/user-attachments/assets/2fe002b5-e26c-4af4-acab-faed62aa1954" alt="Screenshot" width="200"/>
<img src="https://github.com/user-attachments/assets/4c3c1dbd-2e99-40f1-8cf9-e55d887a9e7b" alt="Screenshot" width="200"/>
<img src="https://github.com/user-attachments/assets/1c87c675-c947-4436-9fb1-b191a00eb9fa" alt="Screenshot" width="200"/>
<img src="https://github.com/user-attachments/assets/06a7aa52-6d33-4a25-958b-aa6eedb9866b" alt="Screenshot" width="200"/>

## iPhone ScreenShots

<img src="https://github.com/user-attachments/assets/fc464c5a-b471-4f51-85d6-ca123fb4881f" alt="Screenshot" width="200"/>
<img src="https://github.com/user-attachments/assets/55c13682-fbb1-411f-bbe4-864eea350dd9" alt="Screenshot" width="200"/>
<img src="https://github.com/user-attachments/assets/a0a71a06-86c3-4e6d-b197-30238e1ccae6" alt="Screenshot" width="200"/>
<img src="https://github.com/user-attachments/assets/3dab56ac-f4a9-4247-883a-17b4634573a9" alt="Screenshot" width="200"/>
<img src="https://github.com/user-attachments/assets/4a247914-30d5-4657-8416-a544832fe881" alt="Screenshot" width="200"/>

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



