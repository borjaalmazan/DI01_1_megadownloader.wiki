# Installation and Initial Setup

**MEGADOWNLOADER 1.0** is a graphical interface that utilizes two downloading and conversion tools. For the application to function correctly, we need to configure the installation of both tools.

---

## 1. System Requirements

Before starting, makes sure that these components are installed on your computer:

- [ ] **Java 24** (or higher).
- [ ] **Maven** (to compile and build the project).

---

## 2. Downloading External Tools

The application needs to connect to `yt-dlp` (for downloading) and `FFmpeg` (for extracting and converting audio to MP3).

### Step 2.1: Download yt-dlp
1. Go to the official yt-dlp repository: [Download yt-dlp](https://github.com/yt-dlp/yt-dlp?tab=readme-ov-file#installation).
2. Download the `yt-dlp.exe` executable file.
3. Save it in a folder (e.g., `C:\Tools\MegaDownloader\`).

### Step 2.2: Download FFmpeg
1. Go to the Gyan page: [Download FFmpeg](https://www.gyan.dev/ffmpeg/builds/).
2. Download the compressed version and extract its contents.
3. Locate the **`ffmpeg.exe`** and **`ffprobe.exe`** files (inside the `bin` folder).

> **VERY IMPORTANT:** For the automatic detection system to work , copy `ffmpeg.exe` and `ffprobe.exe` and paste them **into the same folder** where you saved `yt-dlp.exe`.

---

## 3. Compiling and Launching the Application

With the tools downloaded, we can run the project.

1. Open your terminal.
2. Navigate to the root folder of the MEGADOWNLOADER project.
3. Execute the following Maven command to compile and launch:

```bash
mvn clean compile
```

You will see the **Login** screen. Enter your email and password to access the application.

<img width="600" height="500" alt="login" src="https://github.com/user-attachments/assets/03d43e4a-25ec-48da-9653-f649dcefc32d" />

---

## 4. Application Configuration (First Use)

The first time you log in, the application will ask you to specify where you saved the tools.

* In the application's bar menu, go to **Edit > Preferences**.
* Under the *yt-dlp location* section, click the **"Change location"** button.
* Locate and select the `yt-dlp.exe` file.
* *(Optional)*: In *Download directory*, click **"Change Download directory"** to choose the folder where you want your videos and audios to be saved. Without this option,will be save in project folder by default.
* Click **Save** to apply the changes.


<img width="700" height="500" alt="preferences" src="https://github.com/user-attachments/assets/a2eea1c4-cf6e-4d28-b66f-362ff76be9c8" />


> **Manual FFmpeg Configuration:** If for any reason you decided to save FFmpeg in a different folder than yt-dlp, you can open the `config.txt` file created in the project folder and manually add this line: `ffmpegPath:"C:\your\path\to\ffmpeg"`.

---

**That's all** Your application is now fully configured.

**Next step** Move on to the **[[User Guide|User Guide]]** to do your first download.