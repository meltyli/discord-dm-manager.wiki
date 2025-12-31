### Welcome to the discord-dm-manager wiki!

This script will automatically reopen ALL of your discord DM's in batches. Each batch will run an instance of Discord Chat Exporter (DCE) per channel as it only can access currently opened messages.

### How do I use this script?

Follow these instructions to use this script after extracting the files.

Working as of 2026/01/01.

1. **Get Node.js and change directory**:
   - Ensure Node.js is installed. You can download Node.js using this link: https://nodejs.org/
   - Run this command to change the current directory in your terminal:
    ```bash
    cd "/insert/path/to/discord-dm-manager"
    ```

2. **Install package dependencies**:
    - Run this command to install `axiom` and `dotenv` packages using the `package.json` file.
    ```bash
    npm install
    ```

3. **Run the script**:
   - Run the script in your terminal using `node` and follow prompts:
    ```bash
    npm start
    ```

---

Instructions on getting your data can be found here: [Assembling your data](https://github.com/meltyli/discord-dm-manager/wiki/Assembling-your-data)

Visit this page if you want to learn more about the tool: [Explanation](https://github.com/meltyli/discord-dm-manager/wiki/Explanation)