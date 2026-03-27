# Manual Windsurf Binary Update & SUID Sandbox Fix for Ubuntu Linux

If you manage your Windsurf installation manually (e.g., keeping the binary folder in `~/Applications` and using a symlink) rather than using the APT repository, updating requires a few specific steps. This guide covers how to grab the dynamically generated download link and fix the fatal `chrome-sandbox` permission error that occurs after extracting the tarball.

## 1. Download the Latest Stable Binary

Codeium uses dynamic URLs for their binary downloads, so a standard `wget` to a static link will return a 404. 

Use this one-liner to query the Windsurf API, extract the correct URL, and download it as `windsurf-linux-x64.tar.gz` to your current directory:

```bash
URL=$(curl -s [https://windsurf-stable.codeium.com/api/update/linux-x64/stable/latest](https://windsurf-stable.codeium.com/api/update/linux-x64/stable/latest) | grep -o '"url":"[^"]*"' | cut -d'"' -f4) && wget "$URL" -O windsurf-linux-x64.tar.gz
```

## 2. Extract the Archive

Extract the downloaded tarball. This will output a folder simply named `Windsurf`.

```bash
tar -xzf windsurf-linux-x64.tar.gz
```

Move or swap this new `Windsurf` folder into your preferred directory (e.g., `~/Applications/windsurf-1.13.9/`), replacing the old one. Keep your existing symlink pointing to the executable inside this folder.

## 3. Fix the `chrome-sandbox` Core Dump Error

### The Issue
Because Windsurf is an Electron app, it relies on the `chrome-sandbox` helper binary to isolate processes securely. When you extract the `.tar.gz` file as a standard user, Linux automatically strips the root ownership from this file for security reasons. 

If you try to run Windsurf without fixing this, you will get an error like this and the app will crash:
> `FATAL:sandbox/linux/suid/client/setuid_sandbox_host.cc:166] The SUID sandbox helper binary was found, but is not configured correctly. Rather than run without sandboxing I'm aborting now.`

### The Fix
The `chrome-sandbox` file must be owned by `root` and have the SUID bit set (`mode 4755`). Run the following two commands, ensuring you adjust the path to point to your specific installation directory.

**1. Change ownership to root:**
```bash
sudo chown root:root ~/Applications/windsurf-1.13.9/Windsurf/chrome-sandbox
```

**2. Set the correct SUID permissions:**
```bash
sudo chmod 4755 ~/Applications/windsurf-1.13.9/Windsurf/chrome-sandbox
```

Once this is done, you can launch Windsurf from your terminal as usual:
```bash
windsurf .
```
