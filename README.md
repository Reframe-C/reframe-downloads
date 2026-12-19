# Reframe Capture for Mac

Turn a website into editable layers on a local canvas, then send your work to Figma.

[Download page](https://reframe-c.github.io/reframe-downloads/) · [Published releases](https://github.com/Reframe-C/reframe-downloads/releases)

[Download the latest Mac installer](https://github.com/Reframe-C/reframe-downloads/releases/latest/download/Reframe-Capture.dmg). GitHub's automatic source archives contain this page only.

## Before installing or upgrading to 0.41.6

**A Reframe license key and an internet connection are required for activation.** Each key covers one Mac for 21 days from first activation. If you already have a license, use the same Mac and connect once to migrate it. Upgrading does not extend your license. If you do not have a key, contact the person who invited you before upgrading.

Reframe checks access at launch and every six hours while open. Offline access lasts up to 72 hours after the last successful check, within the original term. Your local projects remain on disk when access expires. Keep your key private.

The Mac app includes Chrome extension 0.25.5. After upgrading, reload the unpacked extension in Chrome and check its version. For improved gallery and heading capture, use **Add as new** to keep earlier edits.

## Installation

1. Quit Reframe and back up your projects before upgrading. Open the DMG and drag Reframe Capture to Applications. Replace the existing app if prompted. Eject the disk image.
2. Open Reframe Capture from Applications. Enter your key if prompted. Open a web project or create one from the dashboard.
3. For Chrome, remove any older unpacked Reframe extension first. In Reframe open **Integrations → Google Chrome → Prepare folder → Copy path**. In Chrome Extensions enable Developer mode and select **Load unpacked**. Press **⇧⌘G**, paste the path, press Return and select the folder. Open a web project and click the extension on a website to verify its name. If you move the app, use **Repair connection**.
4. For Figma Desktop, follow the setup guide below.

## Connect to Figma Desktop

![Reframe’s Figma setup showing Copy path, Repair files and Pair plugin](figma-install-guide.png)

1. In Reframe, open **Integrations → Figma → Prepare folder**. Choose **Copy path**. If the steps are hidden, click **Setup guide**.
2. Open an editable design in Figma Desktop. Choose **Plugins → Development → Import plugin from manifest**. Press **⇧⌘G**, paste the path, press Return, then open **manifest.json**.
3. Run **Plugins → Development → Reframe Import** in your design. Keep the plugin open.
4. In Reframe, click **Pair plugin → Copy code**. Paste the eight digits into Reframe Import and click **Connect** within two minutes. Reframe confirms the connection.
5. Choose **Figma → Send to Figma** on your canvas. Review the design in the plugin before importing.

If files are missing or damaged, choose **Repair files** and import the restored manifest. The files stay together in `~/Extensions/Reframe Import`. Pairing lasts for the current session.

Only use installers signed and notarized for macOS. Keep macOS security checks enabled.
