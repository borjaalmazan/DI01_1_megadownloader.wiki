# Troubleshooting (Common Issues)

Solutions to the common problems when using **MEGADOWNLOADER 1.0**.
---

### Error: "ffprobe and ffmpeg not found" when trying to extract audio
**The Problem:** You have checked the *Audio Only* box to download an MP3, but the download fails and displays this error.

**The Solution:**
The program cannot locate the audio tools. This can be fixed in two ways:
1. **Quick Fix:** Make sures that the `ffmpeg.exe` and `ffprobe.exe` files are saved in the **same folder** as your `yt-dlp.exe` file.
2. **Advanced Fix:** If you want to keep FFmpeg in a different folder, open the `config.txt` file (located in the project folder) and add this line with the correct path:
   `ffmpegPath:"C:\your\path\to\ffmpeg"`

---

### Issue: The application "freezes" on the Login screen
**The Problem:** After entering your email and password, the button stays on "Logging in..." and the cursor shows a wait icon.

**The Solution:**
The login process take a few seconds. The application temporarily disables the fields while verifying the data to prevent duplicate clicks. **Wait a few moments**, and you will automatically enter the main window.

---

### Issue: Context menu options are not responding
**The Problem:** In the *Manage Media* panel, when clicking on a file and selecting 'Play' or 'Open Folder', the action is not executed.

**The Solution:**
To execute any of the menu options in the table, **you must double-click** the option.

<img width="700" height="550" alt="gestion_media" src="https://github.com/user-attachments/assets/56fa0512-726d-40a7-8371-c3d99ae5610b" />


---

### Need more help?
If your issue is not listed here, please open a new "Issue" detailing the error on our [GitHub Repository](https://github.com/borjaalmazan/DI01_1_megadownloader/issues).

---
[[Back to Home|Home]]