# Reframe Capture for Mac

Turn a website into editable layers on a local canvas, then send your work to Figma.

[Download page](https://reframe-c.github.io/reframe-downloads/) · [Published releases](https://github.com/Reframe-C/reframe-downloads/releases)

[Download the latest Mac installer](https://github.com/Reframe-C/reframe-downloads/releases/latest/download/Reframe-Capture.dmg). GitHub's automatic source archives contain this page only.

## Installation

1. Open the DMG and drag Reframe Capture to Applications. Eject the disk image.
2. Open Reframe Capture from Applications. Choose **Continue to workspace** to start without connecting other apps.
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
