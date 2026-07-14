# Xarui

Xarui is a lightweight Windows utility designed for game automation and multi-account management, named after its creator, xarui. It features a built-in Discord bot integration for remote account control and a customizable multi-key keyboard macro loop.

## Features

* **Discord Alt Mover:** Control account movement remotely using Discord bot commands.
* **Multi-Key Macro Engine:** Automate key presses across up to 7 distinct slots with independent, custom interval delays.
* **Modern GUI:** Built with a clean, dark-themed interface designed to run unobtrusively on Windows.

## Installation

1. Download `XaruiMacro.exe` from this repository.
2. Place the executable in a folder of your choice.
3. Run `XaruiMacro.exe`.

## How to Use

### 1. Remote Alt Mover (Discord Bot)
Use this feature to command your alt account to move to specific fields remotely via Discord.

* **Step 1:** Go to the Discord Developer Portal, create a bot, and get your **Bot Token**.
* **Step 2:** Invite the bot to your Discord server and copy the **Channel ID** of the text channel you want to use for commands.
* **Step 3:** Open `Xarui`, go to the **Alt Mover** tab, paste your token and channel ID, and click **Connect**.
* **Step 4:** Once connected, clicking any of the field buttons in the GUI will send a command (e.g., `followto Sunflower`) directly to your Discord channel.
* **Step 5:** Your alt account—running **aqts-aqts's Tad Sync macro**—will read these incoming commands from the Discord channel and automatically navigate to the designated field.

### 2. Auto-Keys (Keyboard Macro)
Use this to automate in-game hotkeys or item uses on set intervals.

* **Step 1:** Go to the **Auto-Keys** tab.
* **Step 2:** Check the box next to each hotkey slot (Keys 1 through 7) you want to activate.
* **Step 3:** Enter the desired delay in seconds in the input box next to each key (e.g., `5.0` to press that key every 5 seconds).
* **Step 4:** Click **Start Macro Loop**. 
* **Step 5:** You will have a **3-second delay** to click back into your Roblox game window before the keypresses begin. Click **Stop Macro Loop** at any time to halt the automation.

## Credits

* **Developer:** Created by [xarui](https://github.com/xarui-16180).
* **Tad Sync Integration:** Designed to work seamlessly alongside the Tad Sync macro extension created by [aqts-aqts](https://github.com/aqts-aqts).
* **Inspirations:** * Inspired by the original concept from Revolution's Alt Director.
  * Inspired by the concept from syspalk's [boost-helper](https://github.com/Syspalkius/Boosting-Assistance-Macro).