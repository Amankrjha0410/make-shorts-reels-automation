# Automated Multi-Platform Short-Video Publishing Workflow

A zero-cost (`₹0/month`) scheduled automation built with **Make.com** that polls a **Google Sheets** tracker, fetches ready videos from **Google Drive**, stages media through **Cloudinary**, and auto-publishes to both **YouTube Shorts** and **Instagram Reels** before updating the row status to `Posted`.

---

## Architecture Flow

```mermaid
flowchart LR
    A["Google Sheets<br/>(Upload_Tracker)"] -->|"Status = Ready<br/>& Publish_Date = Today"| B["Google Drive<br/>(Download Video File)"]
    B -->|"Binary Data + MIME"| C["Cloudinary<br/>(Upload Video → Secure URL)"]
    B -->|"File Data + Name"| D["YouTube Shorts<br/>(Upload Video - Public)"]
    C -->|"Public HTTPS Secure URL"| E["Instagram Reels<br/>(Create Reel, Cover Frame 0)"]
    D --> F["Google Sheets<br/>(Update Row → Posted)"]
    E --> F
```

---

## Tech Stack

* **Orchestration:** Make.com (Free Plan — scheduled runs)
* **State Tracker / Queue:** Google Sheets (`Upload_Tracker`)
* **Cloud Storage:** Google Drive (`stories_upload`)
* **Public CDN Staging:** Cloudinary (Free Plan — Base64 Data URI video upload)
* **Destinations:** YouTube Shorts & Instagram Business Reels

---

## Google Sheet Schema (`tracker_template.csv`)

| Column | Purpose | Example |
| :--- | :--- | :--- |
| `Part` | Episode / video label | `Part 1` |
| `Title` | YouTube Shorts title | `Sample Story - Part 1 #Shorts` |
| `Caption` | Instagram Reel caption + hashtags | `Episode 1 caption #HorrorShorts #Reels` |
| `Description` | YouTube video description | `Full episode description...` |
| `Video_File_ID` | Google Drive file ID of the `.mp4` | `<your_drive_file_id>` |
| `Cover_File_ID` | Optional cover image ID (blank when baked at Frame 0) | *(blank)* |
| `Publish_Date` | Scheduled upload date (`YYYY-MM-DD`) | `2026-12-25` |
| `Status` | Queue state (`Ready` → `Posted`) | `Ready` |

---

## Schedule & Free-Tier Limits

* **Schedule:** Runs automatically at **1:00 PM IST** (`12:55` trigger) and **9:00 PM IST** (`20:55` trigger) during high-frequency publishing, or once daily at **9:00 PM IST**.
* **Cost:** Runs within free-tier quotas across Make.com, Google Drive, Cloudinary, YouTube API, and Instagram Graph API.

---

## Real Challenges Solved During Setup

1. **Date-filter mismatch (`formatDate`):** Typed `now` as plain text instead of selecting Make.com's `now` date chip — fixed using `formatDate(now; YYYY-MM-DD)`.
2. **Wrong file downloaded from Google Drive:** The Drive module was pointed at the Sheet instead of the video column — re-mapped to `Video_File_ID (Column E)`.
3. **Instagram Graph API `Error 2207076`:** Instagram could not fetch raw Google Drive download links directly. Added **Cloudinary** as a staging layer to generate a direct public HTTPS `Secure URL` for the Reels module (with `Cover Frame = 0`).
4. **Row status not updating (`Update a Row`):** Mapped `Row number` correctly with `Table contains headers: Yes` and updated `Status (Column H)` to `Posted`.
5. **YouTube uploading as `Unlisted`:** Changing `Privacy Status` to `Public` required clicking both **OK** in the module popup and **Save** (`Ctrl+S`) on the scenario toolbar.

---

## Setup Guide

1. Create a copy of `tracker_template.csv` as a Google Sheet named **`Upload_Tracker`**.
2. Create a Google Drive folder (e.g., `stories_upload`) and upload your vertical `9:16` `.mp4` videos. Paste each video's Drive File ID into Column E (`Video_File_ID`) and set `Status` to `Ready`.
3. Import your sanitized `blueprint.json` into **Make.com**.
4. Connect your own **Google Sheets**, **Google Drive**, **Cloudinary**, **YouTube**, and **Instagram Business** accounts.
5. Set the schedule timer, save the scenario (`Ctrl+S`), and toggle it **ON**.

---

## Security Note

Do **not** commit API keys, OAuth tokens, Cloudinary credentials, or private Google Sheet / Drive IDs to this repository.