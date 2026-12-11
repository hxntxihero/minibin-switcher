<div align="center">

<img src="https://github.com/user-attachments/assets/8378c3ae-9eba-4354-973d-64d26ef1aa6c" alt="MiniBin icons in light and dark Windows themes" width="100%">

<h3>Your recycle bin, matching your theme.</h3>

<p>A small script that switches MiniBin icons with Windows 10 and 11 light and dark mode.<br>Made to run with Auto Dark Mode.</p>

</div>

### What it does

- Black icons in light mode, white icons in dark mode.
- Restarts MiniBin, so the new icon shows right away.

### Set up

1. Move `MiniBin.exe` and its files to `%APPDATA%\MiniBin`. This avoids permission errors.
2. Add your icons next to the script. They are not included.

```text
├── switcher.ps1
├── run.bat
└── icons/
    ├── black/
    └── white/
```

3. In Auto Dark Mode, open **Scripts**, add a script and point it to `run.bat`.
4. In `scripts.yaml`, use single quotes around paths:

```yaml
Command: 'C:\path\to\your\folder\run.bat'
ArgsLight: ["Light"]
ArgsDark: ["Dark"]
```

### Good to know

- Each switch **deletes every `.ico` file** in `%APPDATA%\MiniBin` before copying the new set. Keep a backup of icons you want.
- A log is written to `minibin_debug.txt` on your desktop.
- If the empty icon still looks stock, rename or delete the `res` file in the MiniBin folder.

### Licence

[MIT](LICENSE)
