# n8n Workflow Guide: Automated ORV Manga Recap Video Generation (Corrected)

This guide provides instructions on how to use the provided `main.workflow.json` file to set up your n8n workflow.

## Quickstart: Importing the Workflow

The accompanying `main.workflow.json` file contains the complete, ready-to-run workflow. All nodes are pre-configured and connected.

1.  **Import the file:** In your n8n dashboard, go to `File > Import from File...` and select the `main.workflow.json` file.
2.  **Set up credentials:** You will need to create credentials for Google (for both Sheets and Drive/YouTube) and Perplexity.
3.  **Configure Environment Variables:** In your n8n instance, you must set the following environment variables:
    *   `PERPLEXITY_API_KEY`: Your Perplexity API key.
    *   `GOOGLE_API_KEY`: Your Google Cloud API key for the TTS service.
    *   `GOOGLE_SHEET_ID`: The ID of your "ORV_Pipeline" Google Sheet.
    *   `GOOGLE_DRIVE_FOLDER_ID`: The ID of the Google Drive folder where your videos will be uploaded.
    *   `FONT_FILE_PATH`: The absolute path to a `.ttf` font file in your n8n execution environment (e.g., `/usr/share/fonts/truetype/dejavu/DejaVuSans-Bold.ttf`).
    *   `N8N_CREDENTIALS_ID`: The ID of your n8n credentials for Google and Perplexity.

## Workflow Breakdown

The following is a high-level overview of the nodes included in the JSON file.

### PHASE 1: INPUT & SCRIPT GENERATION

1.  **Google Sheets Trigger:** Kicks off the workflow when a row in your `ORV_Pipeline` sheet is updated to `pending`.
2.  **Set Variables:** Initializes key variables like `tempDir` and `outputVideo`.
3.  **Perplexity API:** Generates the video script, title, and description.
4.  **Split Script:** Uses a robust method to split the script into individual sentences.

### PHASE 2: ASSET PREPARATION

5.  **Google Drive List:** Fetches the list of manga panels for the chapter.
6.  **Google TTS:** Generates an MP3 for each sentence.
7.  **Measure Audio Duration:** Uses `ffprobe` to get the exact duration of each audio file.

### PHASE 3: PERFECT SYNC CALCULATION (CORRECTED)

8a. **Calculate Durations:** This new node calculates the `total_audio_duration` and a uniform `panel_duration` based on the user's formula (`total_audio_duration / panel_count`).
8b. **Sync Mapping:** This node now uses the uniform `panel_duration` for every panel, ensuring perfect synchronization as requested.

### PHASE 4: VIDEO RENDERING

9.  **Download & Process Panels:** Downloads, filters, and resizes the manga panels.
10. **Generate FFMPEG Concat File:** Creates the `concat.txt` file needed by FFmpeg.
11. **Merge Audio Files:** Combines all the sentence audio files into a single track.
12. **Render Base Video:** A two-step process to first create a slideshow and then apply a smooth, continuous Ken Burns effect. The audio is encoded in `AAC 192kbps` as requested.
13. **Add Timestamp Overlays:** Adds the chapter markers to the video.
14. **Generate Thumbnail:** Creates the thumbnail.

### PHASE 5 & 6: DISTRIBUTION, CLEANUP, & ERROR HANDLING

15. **Upload to Google Drive:** Archives the final video.
16. **Upload to YouTube:** Publishes the video.
17. **Update Sheet:** Marks the chapter as `done` in your Google Sheet.
18. **Cleanup:** Removes the temporary directory.
19. **Error Handling:** An "On Error" trigger is configured to catch any failures. If an error occurs, it will update the Google Sheet with a `failed` status and the specific error message.
20. **Retry Logic:** All API-based nodes (`HTTP Request`, `Google Drive`, `YouTube`) are configured to automatically retry up to 3 times on failure, making the workflow more resilient to transient network issues.
21. **Code Comments:** All `Code` nodes are commented to explain their logic.

This setup provides a complete, robust, and ready-to-run solution for your automated video generation pipeline.
