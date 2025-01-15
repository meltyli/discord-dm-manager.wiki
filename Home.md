Welcome to the discord-dm-manager wiki!

This script will automatically reopen ALL of your discord DM's. I noticed discord autocloses (without warning) old DM's if your current open DM's are above a certain threshold (~150 from personal experience). This was made if you've ever accidentally closed a DM, and have no idea who you closed the DM with, or simply want to find all your previously closed DM's.

You need 3 simple things.
1) Your discord data package: https://support.discordapp.com/hc/en-us/articles/360004957991-Your-Discord-Data-Package.
2) Your authorization token (which you can get from devtools and inspecting a single request made to discord when you are logged in. Look for the header named "authorization".
3) Your own discordID,which you can get by right clicking your name on discord and clicking "Copy ID". If you don't see the "Copy ID" option: enable "Developer Mode" on discord.

### How do I use this script?

Follow these instructions to use this script after extracting the files.

Working as of 14/01/2025.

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