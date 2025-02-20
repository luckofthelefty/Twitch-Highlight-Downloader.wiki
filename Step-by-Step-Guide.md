# How to Run Twitch Highlights Downloader

This tutorial provides step-by-step instructions on how to run the Twitch Highlights Downloader after the files have been set up and configured.

## Step 1: Open a Command Prompt or Terminal

### Windows:
1. Press **Win + R**, type `cmd`, and press **Enter**.
2. Navigate to the folder where the downloader is located using the `cd` command. For example:
   ```bash
   cd C:\path\to\twitch-highlights-downloader
   ```

### macOS/Linux:
1. Open **Terminal** from Applications or use **Ctrl + Alt + T** on Linux.
2. Navigate to the project directory using:
   ```bash
   cd /path/to/twitch-highlights-downloader
   ```

## Step 2: Ensure Dependencies Are Installed

Run the following command to make sure all required dependencies are installed:
```bash
pip install -r requirements.txt
```

## Step 3: Verify `tokens.json` Has Your Tokens

1. Open `tokens.json` in a text editor.
2. Ensure your **access token** and **refresh token** are correctly entered.

## Step 4: Run the Downloader

To download a specific number of highlights, run:
```bash
python downloader.py <number>
```
For example, to download **5 highlights**:
```bash
python downloader.py 5
```

## Step 5: Monitor the Progress

- Each video will show its own progress bar with the download percentage and speed.
- The **overall progress bar** will update as videos complete downloading.

## Step 6: Handling Errors or Interruptions

- If the script is interrupted (e.g., `Ctrl + C` is pressed), it will attempt to shut down cleanly.
- If OAuth token issues occur, refresh the tokens using the script or manually update `tokens.json`.

---

Your Twitch highlights should now be successfully downloaded to the configured directory!
