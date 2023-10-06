To start working with the new client app, you must first set up Firebase, Apple Store, and Google Play.

## Firebase
Go to [Firebase Console](https://console.firebase.google.com/) 
<details>
<summary>Click 'Add project'</summary>

![image](https://github.com/brthrs/comtoo-deploy/assets/93147753/8c3193d4-3241-469b-8be7-09b00c128c25)

</details>
<details>
<summary>Put project name. e.g. 'Comto - Client name'</summary>

![image (1)](https://github.com/brthrs/comtoo-deploy/assets/93147753/9269562f-b4cb-49e7-adbc-458264ce78bd)

</details>
<details>
<summary>Enable Google Analytics on the second step</summary>

![image (2)](https://github.com/brthrs/comtoo-deploy/assets/93147753/714c17c6-c1b8-4be2-84ce-39a9bdcf1434)

</details>
<details>
<summary>Choose the 'Comto' account to configure Google Analytics on the last step and Click 'Create project'</summary>

![image (3)](https://github.com/brthrs/comtoo-deploy/assets/93147753/9624c50b-1afd-4c8a-b37d-f754630c171b)
![image (4)](https://github.com/brthrs/comtoo-deploy/assets/93147753/168ef499-1d81-4ec8-92a4-fa6ca9917563)

</details>

### Google-services
Now you can get files for the 'google-services' folder.
#### Android
<details>
<summary>Go back to Firebase Console and choose the Android icon under the 'Get started by adding FB to your app'</summary>

![image (5)](https://github.com/brthrs/comtoo-deploy/assets/93147753/f50ea602-f99e-47d8-900a-4a1372d28747)

</details>

<details>
<summary>Put package name, e.g. 'nl.comto.clientname' -> Register app</summary>

![image (6)](https://github.com/brthrs/comtoo-deploy/assets/93147753/f7b06fd3-01fc-49ef-b0af-c1cdef536aa5)

</details>
<details>
<summary>Download `google-service.json` which you can put inside the client's folder now (see README)</summary>

![image (7)](https://github.com/brthrs/comtoo-deploy/assets/93147753/b1c5379e-4e34-408a-ac0d-c9fcaa510a8b)

</details>
<details>
<summary>Click 'Next' and 'Continue' on other steps.</summary>

![image (8)](https://github.com/brthrs/comtoo-deploy/assets/93147753/6ad62e2e-4c93-48e1-a2c6-3e19177ce9bf)

</details>

#### IOS
<details>
<summary>Now go back to Firebase Console and click the IOS icon</summary>

![image (56)](https://github.com/brthrs/comtoo-deploy/assets/93147753/e05db340-1a24-4bcd-a379-7aea63ba253d)
![image (57)](https://github.com/brthrs/comtoo-deploy/assets/93147753/cdd9fc18-51a8-4272-9e34-f2ced66a395b)

</details>
<details>
<summary>Put bundle ID, e.g. 'nl.comto.ios.clientname' -> Register app</summary>

![image (58)](https://github.com/brthrs/comtoo-deploy/assets/93147753/5839ad6d-f2a4-4683-b4c6-6582f8446f58)

</details>
<details>
<summary>Download `GoogleService-Info.plist` which you can put inside the client's folder now (see README)</summary>

![image (59)](https://github.com/brthrs/comtoo-deploy/assets/93147753/ce893c3f-c9c2-4b74-8126-a4247ff6422d)

</details>

- Click the close icon on the left

### Project settings Firebase
<details>
<summary> Go to Project settings, choose the Cloud Messaging tab</summary>

<img width="1792" alt="image (62)" src="https://github.com/brthrs/comtoo-deploy/assets/93147753/d4eb6c17-303f-4003-8f1b-42e0a724edc1">

</details>
<details>
<summary> No APNs auth key -> Upload</summary>

![image (64)](https://github.com/brthrs/comtoo-deploy/assets/93147753/20e17b6b-cf8a-4460-9c2d-496bf425a07c)
![image (65)](https://github.com/brthrs/comtoo-deploy/assets/93147753/27e1e153-e476-4730-92c1-7bcd649a7e89)

</details>

- You need to upload a `.p8` file with the Auth key that you keep saved in a safe place, put also Key ID and Team ID. Click Upload
```sh
Key ID
67CLDH3F8W
TEAM ID
ALUQ4Y2LL2
```

## Google Play Console (Android)
Go to your [Google Play Console](https://play.google.com/console)
<details>
<summary>All Apps -> Create app button</summary>

![image (9)](https://github.com/brthrs/comtoo-deploy/assets/93147753/e3c7847d-b0dd-4df8-a885-05f0d9830921)

</details>
<details>
<summary>Put all the details (name, language, choose 'App' and 'Free', and check that you accept Declarations) -> click 'Create app'</summary>

![image (10)](https://github.com/brthrs/comtoo-deploy/assets/93147753/ebbb3bdd-aff7-4493-a7cc-2c22fe1244e8)

</details>
<details>
<summary>Go to the Dashboard of the App, open tasks in the 'Set up your app' section, and go through each of them. For now, you can look and use the setup you already have in previous apps. Click 'Save' inside every task when you finished.</summary>

![image (11)](https://github.com/brthrs/comtoo-deploy/assets/93147753/1ce373d9-1b7e-40fb-99f2-66c4af2143c4)

</details>

#### Tasks
<details>
<summary> Set privacy policy. Use the link - https://comto.nl/privacyverklaring/ </summary>

![image (12)](https://github.com/brthrs/comtoo-deploy/assets/93147753/68137e06-d334-4627-9911-d47ef1bef9e5)

</details>
<details>
<summary> App access. Choose 'All or some functionality in my app is restricted' -> Add instructions button: </summary>

![image (13)](https://github.com/brthrs/comtoo-deploy/assets/93147753/1aa931ab-bdc9-4d25-9c09-6e6e137b8606)

</details>
<details>
<summary> Provide login and password, check 'No other information is required to access my app' -> Save </summary>

![image (14)](https://github.com/brthrs/comtoo-deploy/assets/93147753/f450bdd1-2a6a-4371-a1bc-b636818f8c44)

</details>
<details>
<summary> Ads. Choose 'No, my app does not contain ads' -> Save </summary>

![image (16)](https://github.com/brthrs/comtoo-deploy/assets/93147753/5196ee59-1938-4bb1-8bb1-d2f6ce74334c)

</details>
<details>
<summary> Content rating -> click 'Start questionnaire': </summary>

![image (17)](https://github.com/brthrs/comtoo-deploy/assets/93147753/7f05526e-cac1-4708-81eb-536b64a9b325)
![image (18)](https://github.com/brthrs/comtoo-deploy/assets/93147753/5d2bf20e-2fac-4b44-afea-8dc1751e63d9)
![image (19)](https://github.com/brthrs/comtoo-deploy/assets/93147753/dd163ae4-74c4-41a5-b659-3e1cadd00944)
![image (20)](https://github.com/brthrs/comtoo-deploy/assets/93147753/9734d60f-728c-4cbe-804c-b7f866e008de)
![image (21)](https://github.com/brthrs/comtoo-deploy/assets/93147753/2c422e6e-7c66-4e3e-8a94-61b026ded9b5)

</details>

   1. Email: `esme@doubleguns.nl`. Category - 'Social or communication'
   2. Fill in the questionnaire for 'Social or communication'
   3. Check the summary and Save

<details>
<summary> Target audience </summary>

![image (22)](https://github.com/brthrs/comtoo-deploy/assets/93147753/e15bc51f-cc5c-48e8-a588-dac01858714e)
![image (23)](https://github.com/brthrs/comtoo-deploy/assets/93147753/c1e52c59-73b3-4890-9d50-7c5538eafccd)
![image (24)](https://github.com/brthrs/comtoo-deploy/assets/93147753/90190891-b8ac-4296-a51d-b4c7f6a71517)

</details>

   1. Check all the ages 13 and over
   2. Appeal to children - 'No'
   3. Check the summary and Save

<details>
<summary> News apps -> No </summary>

![image (25)](https://github.com/brthrs/comtoo-deploy/assets/93147753/f5df6664-46c9-47e0-b2fb-9f58e31f3f04)

</details>
<details>
<summary> COVID-19 -> My app is not a publicly available COVID-19 contact tracing or status app </summary>

![image (26)](https://github.com/brthrs/comtoo-deploy/assets/93147753/3dee7980-6735-4169-a687-38416ba254a9)

</details>
<details>
<summary> Data safety </summary>

![image (27)](https://github.com/brthrs/comtoo-deploy/assets/93147753/ca1c7c94-53d0-4dec-9013-4bcd4bffd6c3)
![image (28)](https://github.com/brthrs/comtoo-deploy/assets/93147753/b2a7c7c6-e04c-4c88-96e9-692e38196a71)
![image (29)](https://github.com/brthrs/comtoo-deploy/assets/93147753/d866e8fd-0d85-472f-97f2-f2e081ea6a53)

</details>

   1. Overview -> Next
   2. Data collection - 'No'

<details>
<summary> Government apps - 'No' </summary>

![image (30)](https://github.com/brthrs/comtoo-deploy/assets/93147753/323ad7b1-af59-443a-a1b1-8e8d1ab1f4c3)

</details>
<details>
<summary> Financial features. Check 'My app does not provide any financial features' </summary>

![image (31)](https://github.com/brthrs/comtoo-deploy/assets/93147753/e6bf0f6d-a90e-419a-a74b-9f0c5aeb8868)

</details>
<details>
<summary> Select an app category and provide contact details - App, Communication </summary>

![image (32)](https://github.com/brthrs/comtoo-deploy/assets/93147753/9d6cebe2-6865-42e6-b31f-5579b9b325db)

</details>
<details>
<summary> Set up your Store Listing </summary>

![image (33)](https://github.com/brthrs/comtoo-deploy/assets/93147753/37de5406-6ab6-4500-ae3f-16f515f7c3bf)

</details>

```sh
info@comto.nl
+31854010960
https://comto.nl/
```

#### Other settings

<details>
<summary> On the sidebar go to 'Grow' -> 'Store presence' -> 'Store setting'. Uncheck 'External marketing'. </summary>

![image (34)](https://github.com/brthrs/comtoo-deploy/assets/93147753/7aa4be7d-5b36-4fe7-be3b-1c77cb2f896c)

</details>
<details>
<summary> Now go to 'Grow' -> 'Store presence' -> 'Main store listing'. Fill in the information </summary>

![image (35)](https://github.com/brthrs/comtoo-deploy/assets/93147753/b81ef291-1df9-4304-b7e8-833088f51765)

</details>

1. App name, e.g. 'COMTO - Client name'
2. Short description
```sh
De COMTO app is een intern communicatie platform beschikbaar voor alle devices.
```
3. Full description
```sh
Het doel van COMTO is het digitaal verbinden van medewerkers, leden en dergelijke en het digitaal communiceren van medewerkers en leden onderling.
```
- Graphics
1. App icon - upload a `playstore.png` file (see README for how to generate icons)
2. Feature graphic - upload `app_afbeeldingen_functieafbeelding.png` (make sure it has a size of 1024px by 500px)
3. Phone screenshots - upload these files -> Save
```sh
app_afbeeldingen_1242x2688_1.png
app_afbeeldingen_screenshot_2_1242x2688.png
app_afbeeldingen_screenshot_3_1242x2688.png
app_afbeeldingen_screenshot_4_1242x2688.png
```

<details>
<summary> Go back to the Dashboard and choose 'Select countries and regions' in 'Create and publish a release'. </summary>

![image (36)](https://github.com/brthrs/comtoo-deploy/assets/93147753/b08ad778-e88e-4b93-994a-4ebef707d15c)
![image (37)](https://github.com/brthrs/comtoo-deploy/assets/93147753/afa38f97-9428-4414-accc-2e5979d749c0)
![image (38)](https://github.com/brthrs/comtoo-deploy/assets/93147753/6a9c2ebc-2e47-4a32-992c-cf99b7a840e8)

</details>

- Click  'Add countries/regions', select all countries, and Save.

<details>
<summary> In Tab 'Release' -> Production -> Create new release </summary>

![image (39)](https://github.com/brthrs/comtoo-deploy/assets/93147753/8da6015b-b276-4d1a-bd7e-376b3e8c79f3)
![image (40)](https://github.com/brthrs/comtoo-deploy/assets/93147753/4f8e50ad-3977-4bda-835f-ed81e40cb3f8)
![image (41)](https://github.com/brthrs/comtoo-deploy/assets/93147753/cc9cefce-d8bf-41ec-b371-727c3a568d44)

</details>

- In 'App bundles' click on 'Choose signing key' -> Use Google-generated key
- If you have the release already it will show up on the last screen, if not - run the Fastlane to release the app for the client.

You are finished with the Android part now.

## Apple Developer (IOS)
- Go to your [Apple Developer](https://developer.apple.com/) -> choose 'Account' in the menu and log in.
- In the 'Certificates, IDs & Profiles' section go to 'Identifiers'
- Click on the plus sign to add an identifier
- Choose 'App IDs'
- Select the type 'App' and Continue
- Put description, e.g. 'Comto Client name' and Bundle ID, e.g. `nl.comto.ios.clientname`
- Find and check 'Push notifications' in the list above -> Register
- In Profiles click on the plus sign to add a profile
- Check 'App Store' in the Distribution section -> Continue
- Choose 'App ID' -> Continue
- Select the certificate, put the Provisioning profile name, e.g. 'COMTO App - Client name' -> Generate
- Download

- Go to your [App Store Connect](https://appstoreconnect.apple.com/apps)
- Click the plus icon to create a new app
- Put the information. Platform - IOS, Name - 'COMTO - Client name', primary language, choose bundle ID, SKU - 'nl.comto.ios.clientname', 'Full access'  -> Create.
- 

You are finished with the IOS part now.

