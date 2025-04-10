### Welcome to the discord-dm-manager wiki!

This script will automatically reopen ALL of your discord DM's (excluding ones with deleted users) in batches. You may use this in tandem with Discord Chat Exporter as when exporting DMs, it only can access all currently opened messages.

### How do I use this script?

Follow these instructions to use this script after extracting the files.

Working as of 15/01/2025.

1. **Get Node.js and change directory**:
   - Ensure Node.js is installed. You can download Node.js using this link: https://nodejs.org/
   - Run this command to change the current directory in your terminal:
    ```bash
    cd "/insert/path/to/discord-dm-manager/src"
    ```

2. **Install package dependencies**:
    - Run this command to install `axiom` and `dotenv` packages using the `package.json` file.
    ```bash
    npm install
    ```

3. **Run the script**:
   - Run the script in your terminal using `node` and follow prompts:
    ```bash
    node discord-dm-manager.js
    ```

---

Instructions on getting your data can be found here: [Assembling your data](https://github.com/meltyli/discord-dm-manager/wiki/Assembling-your-data)

Visit this page if you want to learn more about the tool: [Explanation](https://github.com/meltyli/discord-dm-manager/wiki/Explanation)