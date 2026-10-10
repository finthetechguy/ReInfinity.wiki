## PS3 ReInfinity Tutorial

**_Disney Infinity compatibility_**
| Version | Supported |
|---------|-----------|
| 1.0     | ✅         |
| 2.0     | ❌         |
| 3.0     | ❌         |

## Prerequisites
- ReInfinity server
- PlayStation 3 with CFW/HFW
  - Use the internet for instructions
- A network connection
- FTP client
  - e.g. FileZilla

## Instructions

### Downloading

1. Go to the [Releases](../releases) tab of the ReInfinity GitHub repo.
2. Download `ReInfinity-PS3.zip`.
3. Extract it's contents to a new directory.

### Configuration

1. In the extracted directory, go to `dev_hdd0/reinfinity`.
2. You should see 3 files.
<img width="145" height="91" alt="{CA655E33-3E26-40AF-9181-79D2B9ED9D16}" src="https://github.com/user-attachments/assets/7f2a2718-39a1-48f7-97cd-f0ecdb7b3514" />

3. Create a copy of `config.example.txt` and call it `config.txt`.
4. Edit the values in config.txt from the existing example data, the comments explain each key and value options.

### Installation

1. Power on the PlayStation 3 to a modded environment.
2. Ensure FTP is enabled, webMAN MOD enables it in the background by default.
    - You can find your IP address in XMB at 'Settings > Network Settings > Settings and Connection Status List'
3. Open your preferred FTP client and connect to the PS3.
    - IP/Host will be the IP address of your console
    - The port should be 21 by default.
    - Credentials not needed, you can connect without/anonymously.
4. Navigate to `dev_hdd0/` and create a new folder called `reinfinity`.
5. Copy the files from the `reinfinity` directory from the extracted ZIP, including the new `config.txt` into this new directory.
6. Go back to `dev_hdd0/`, download and open `boot_plugins.txt` in your preferred text editor.
7. Add this line to the file:
    ```
    /dev_hdd0/reinfinity/reinfinity_vsh.sprx
    ```
8. Save it and upload it back to PS3 FTP at `dev_hdd0/`, confirming overwrite prompt.
9. Restart your PS3.

### Verification
1. Start ReInfinity on your host device, by running `node index` in the root of the ReInfinity repo, ensuring your port and device's IP matches what was set in `config.txt`
2. Launch Disney Infinity 1.0/2.0/3.0 on your PS3.
3. While the game is starting/intro screen, you should see a notification showing the redirect and config set previously in `dev_hdd0/reinfinity/config.txt`.
4. Watch the terminal output from the ReInfinity server after pressing START on the title screen, if you see requests, then the plugin is working and your config is correct.

### Troubleshooting

**_The game is asking me to login with PSN, but I don't have a PSN account?_**

First, check your `config.txt` in PS3 FTP via `dev_hdd0/reinfinity/config.txt`, and verify `psn_bypass` is to `true`, like:
```
psn_bypass = true
```
Save that back to the PS3.
If that still results in the popup, check that the plugin entry has been added to `dev_hdd0/boot_plugins.txt`.