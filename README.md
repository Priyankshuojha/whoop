# PulseBand
Dark recovery, sleep and strain dashboard for iPhone. Original design; not affiliated with WHOOP or Pebble.
Status: not yet compiled or tested on a device. No screenshots yet.

## A. Free test build (Windows, no Apple fee)
1. On github.com create an account, then New repository (Public).
2. Unzip this project. Click "uploading an existing file" and drag in everything INSIDE the PulseBand folder, including .github. Commit.
3. Check that .github/workflows/build.yml is listed. If not: Add file > Create new file, type that path, paste the contents.
4. Actions tab > Build iOS. Wait for a green tick, open the run, download PulseBand-unsigned and unzip it.
   Red cross: open the failed step and send the first lines containing "error:".
5. Install Sideloadly (sideloadly.io) and Apple's iTunes. Plug in the iPhone, tap Trust, drag in the IPA, sign in with your Apple ID.
6. iPhone: Settings > Privacy & Security > Developer Mode on. Then General > VPN & Device Management > trust your ID.
Lasts 7 days. Apple Health will NOT work this way; use it to test the band.

## B. Signed IPA + TestFlight (US$99/year)
1. Join the Apple Developer Program (Apple Developer app on iPhone).
2. developer.apple.com/account: Identifiers > + > App ID, pick a unique Bundle ID (e.g. com.yourname.pulseband), tick HealthKit.
3. Devices > + : add your iPhone UDID (Apple Devices app on Windows; click the serial number until UDID shows).
4. appstoreconnect.apple.com: Apps > + > New App with that Bundle ID.
5. Users and Access > Integrations > App Store Connect API: create a key with Admin role. Download the .p8 (only once). Note Key ID and Issuer ID.
6. GitHub repo > Settings > Secrets and variables > Actions, add:
   APPLE_TEAM_ID (from Membership details), BUNDLE_ID, ASC_KEY_ID, ASC_ISSUER_ID,
   ASC_KEY_P8 (open the .p8 in Notepad, paste everything).
7. Actions > Build iOS > Run workflow > tick "Signed build + TestFlight".
8. The signed IPA is in the run's PulseBand-signed download. In App Store Connect > TestFlight, add yourself as an internal tester, then install with the TestFlight app.
Never put the .p8 file in the repository.
If a later run says you have too many certificates, revoke old "Apple Development" certificates in the developer portal.

## Bluetooth notes (unverified on Pebble)
Service 6E40FFF0-..., write 6E400002-..., notify 6E400003-.... 16-byte packets; last byte = sum of first 15.
Commands: 0x03 battery, 0x69/0x6A live heart rate. Reported for Colmi/QWatch-family devices.
References: github.com/lukr-99/ring-set, github.com/waldonaldo/colmi-ring
Band sleep and HRV history sync is not implemented.

## GitHub
Create a free account > New repository > "uploading an existing file" > drag in these files.
