# Manual Deployment

## IOS Deployment
**Requirements**
- XCode
- Have an Apple ID account
- Have access to your Apple's team workspace

> If you already have your certificate and account setup, go directly to **Sending to the `App Store Connect`** step

**Certificate configuration**
> Only needed in the first time
- Open [Apple Developer Panel](https://developer.apple.com) -> Go to `Account`
- Go to -> `Certificates, IDs & Profiles`
- Press (+) to add a new certificate
- Select `IOS App Development` and `iOS Distribution` -> Press `Continue`
- Create a certificate signing request following [these steps](https://help.apple.com/developer-account/#/devbfa00fef7)
- Upload this certificate in the **Create a New Certificate** -> `Choose File` area -> Press `Continue`
- `Download` the certificate > Open it > This will automatically add on your `Keychain` app
   - Or you can manually drag-and-drog to the `login` keys

**XCode Account configuration**
> Only needed in the first time
- Open XCode -> Go to `Xcode > Preferences > Accounts`
- Press (+) to add a new account
- Select `Apple ID` -> Press `Next`
- Add your Apple ID and Password -> Press `Next`

**Sending to the `App Store Connect`**
- Open the project in the XCode
- Increase the **App Version** or **Build number** in the `General` tab (Make sure to have the app target selected)
- On your schema -> Keep `Any IOS Device` selected
- Generate the build -> Go to `Xcode > Product > Archive` (This will take a time)
- Once archive process is finished -> The archives window will appear (The same where you access `Xcode > Window > Organizer`)
- Select the most recent generated build -> Press `Distribute App`
- Keep selected:
  - **Distribution method**: App Store Connect
  - **Destination**: Upload
  - **Connect distribution**: Keep everything selected
  - **Re-sign Zelus**: Automatically manage signing (Make sure to have your certificate properly configured to work properly)
- If everything goes right > **Review Zelus.ipa content** will appear > Just press `Upload` (This will take a time)

**Sending to the `TestFlight`**
- Go to App Store Connect > My Apps > Zelus > TestFlight tab
- The most recent uploaded build should appear there in the **Processing** state
- After some minutes > A "exclamation mark" will appear > Click on it > Press **Provide Export Compliance information**
- Mark **No** -> Press `Start Internal Testing`
- It's all set -> The new version will be available for the testers soon enough!

## Android Deployment
**Requirements**
- Make sure to follow all **Start-up instructions** first
- Have google account to access the [Google developer console](https://developer.android.com/distribute/console?hl=pt-br)
- Make sure you have access to the `Zelus IO` organization

**Generating the bundle release (aab file)**
- Open `android` folder -> Run `./gradlew bundleRelease`
  - Make sure you have the keystore (`zelus-app.jks`) file on `android/app` folder. Contact the App manager to get that file.
- After the process complete the `app-release.aab` file will be available on `android.app/build/outputs/bundle/release/` folder

**Publishing on the play store (alfa)**
- Open [Google developer console](https://developer.android.com/distribute/console?hl=pt-br)
- Select `Zelus IO` workspace
- Select `Zelus` app (Make sure to select the correct package name `com.zelus.wallet`)
- On the left side-bar select `Closed(or Alfa) tests`
- Select the active test track `Zelus - Internal tests`
- Press `Create new Release` (the blue button on the right-top)
- Drag-and-drop ther recent generated `app-release.aab` file on the **App Bundles** area
- Press `Save` -> `Review Version` -> Press `Start "Zelus App" Launching`(the blue button on the right-bottom)
- It's all set -> The new version will be available for the testers soon enough!
  - Remember to setup a testers group if don't have one yet on the **Testers** tab

**Publishing on the play store (Promote to production)**
- Go to [Google developer console](https://developer.android.com/distribute/console?hl=pt-br)
- On the left side-bar select `Closed(or Alfa, Beta) tests`
- Select the active test track `Zelus - Internal tests`
- On the latest published version (First item on the list) -> Open **Promote lunch** select box -> Select **Production**


## OTA Updates
**Requirements**
- Have `expo-cli` installed
- Have an expo account

**When to use OTA update**
- OTA does not support native layer updates. Use it in case you want to update the JS layer only
- Or if you just want notify the users about a new version

**Updating the app**
- Login to your expo account running `expo login`
- Run `expo publish`
- It's all set! After some minutes the new bundle will be available for the users when the app be re-opened.

# Troubleshoot
**Native module cannot be null**

This usually happens if:
- Some native dependency module that was not installed via `cocoapods (npx pod-install)`
- Trying to run **Expo Go** in your device
  - Since we are using [Expo Bare Workflow](https://docs.expo.dev/bare/exploring-bare-workflow/) + some native dependencies (i.e. [IAP](https://docs.expo.dev/versions/latest/sdk/in-app-purchases/)). **Expo Go** is no longer supported, so you will need to run in the classic way as described above.

