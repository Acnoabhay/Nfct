# TapLink — Mobile-to-Mobile Sharing Demo

A static web demo for sharing text, URLs and contact details between two phones.

## How it works
- Sender creates a temporary PeerJS room and displays its peer ID as a QR code.
- Receiver scans the QR code (or enters the ID manually).
- PeerJS signaling helps establish a WebRTC data connection.
- The message is sent through the WebRTC data channel.

## Deploy with GitHub Pages
1. Open **Settings → Pages**.
2. Under **Build and deployment**, choose **Deploy from a branch**.
3. Select **main** and **/(root)**, then Save.
4. Wait for the Pages deployment to finish.

The site will be available at https://acnoabhay.github.io/Nfct/

## Requirements
- Both phones need internet access for PeerJS signaling and WebRTC connectivity.
- Use HTTPS and a modern browser.
- Camera permission is required to scan the QR code.
- This is not native NFC peer-to-peer. Browser Web NFC cannot provide phone-to-phone NFC communication.
- PeerJS public cloud signaling and third-party CDN libraries are used.

## Privacy
Messages are not intentionally stored by this static app. WebRTC encrypts data in transit. Do not send sensitive information in this demo.
