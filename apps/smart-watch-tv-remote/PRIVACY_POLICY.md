# Privacy Policy for WatchIt TV Remote

**Last updated:** December 20, 2026

WatchIt TV Remote ("the App") is designed to control compatible Samsung and Roku smart TVs on your local Wi-Fi network from your Apple Watch.

## Data Collection & Transmission
- **No developer servers or analytics:** The App does not include third-party advertising SDKs, analytics trackers, or external backend servers.
- **No personal data sold or shared:** We do not collect, sell, rent, or share your personal information with third parties.

## Local Network & On-Device Storage
To discover and control your TVs on your home network, the App uses:
- **Local IP & Subnet Scanning:** When you initiate a scan in Setup, the App probes devices on your local Wi-Fi subnet over standard local ports (HTTP `:8001` / HTTPS/WSS `:8002` for Samsung; HTTP `:8060` for Roku). Scan results stay on your device and are not sent to us.
- **App Preferences (`UserDefaults`):** Selected TV brand, TV IP address, subnet prefix preferences, and remote UI style (Trackpad vs. Arrow Pad) are stored locally on your device.
- **Pairing Credentials (`Keychain`):** For Samsung TVs that require pairing, the App stores the local pairing token securely in the Apple Watch Keychain. You can clear it at any time via **Settings → Forget pairing**.

## Your Choices
- You can remove stored TV pairing credentials anytime using **Forget pairing** in the App.
- Uninstalling the App removes its locally stored preferences and cached data.

## Contact
If you have questions about this Privacy Policy, please contact the developer at: `support@yourdomain.com` *(replace with your real contact email before publishing)*.
