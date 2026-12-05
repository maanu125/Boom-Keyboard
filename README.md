# Boom-Keyboard
A fun macOS app that plays a shotgun sound on every keystroke. You can also change the audio from shotgun to anything


# Boom Keyboard for Mac 💥

Makes a shotgun sound every time you type. Runs 100% locally on your Mac. No installation, no Python required!

## 🚀 How to Install

1. Download `Boom.zip` from the **Releases** section on the right side of this page.
2. Unzip the file. You will see `Boom.app` and `audio.wav`.
3. **IMPORTANT (Read this first):** Because this app is free and open-source, it is not signed with a $99/year Apple Developer Certificate. macOS will block it the first time you open it. **Here is the easiest way to open it safely:**
   * **Method A (Fastest - Recommended):** Open the **Terminal** app. Type `xattr -cr ` (make sure to include the space at the end). Then, drag and drop `Boom.app` from your Finder window directly into the Terminal window. Press **Enter**. You can now double-click the app normally!
   * **Method B (Without Terminal):** Double-click the app. When the warning appears, click **Done**. Then open your Mac's **System Settings > Privacy & Security**. Scroll down to the "Security" section, and click **"Open Anyway"** next to the Boom message.
4. **Grant Permissions (Crucial):** The app needs permission to hear your keyboard. Go to **System Settings > Privacy & Security**, and turn ON the toggles for `Boom` in **BOTH** the **Input Monitoring** and **Accessibility** sections. *(If you don't see it, click the `+` button and add `Boom.app` from your folder).*
5. Double-click the app. It will run silently in the background. Start typing anywhere!

## 🔊 How to Change the Sound

You can use any sound you want! 
1. Find an audio file you like (it **must** be a `.wav` file).
2. Rename it to exactly `audio.wav`.
3. Replace the existing `audio.wav` file in the same folder as `Boom.app`.
4. Restart the app. It will automatically use your new sound.

## 🛑 How to Stop the App

Because the app runs silently in the background, there is no "Close" button. To stop the sounds:
1. Open **Activity Monitor** (search for it using Spotlight / Command + Space).
2. Search for `Boom` (or `ShotgunKeyboard`) in the top right search bar.
3. Click on it and press the **X** button at the top to quit the process.

## 🛠️ How it works
It uses Python's `pynput` library to listen for keystrokes and macOS's built-in `afplay` to trigger the audio file instantly with zero lag.
