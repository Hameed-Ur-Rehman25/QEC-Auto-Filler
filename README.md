# QEC Survey Auto-Filler (Air University)

A premium Chrome extension designed to automate and complete Quality Enhancement Cell (QEC) course, teacher, and online learning evaluations on the Air University portal with a single click.

Instead of manually clicking hundreds of radio buttons and typing repetitive feedback, this extension automatically detects survey forms, injects an interactive control panel directly on the webpage, and fills out the answers using smart configurations.

---

## 🎥 Demo & How to Use

⭐ **If this extension saves you time, please star this repository!**

Watch the step-by-step video guide on how to load and use the auto-filler:




https://github.com/user-attachments/assets/b1525a2d-97c4-428f-8bbe-2bdf129d7189




<div align="center">
  <a href="https://drive.google.com/file/d/1ZMfEJ7VXsgqeUF-6zcu0QusMqxj7bzb2/view?usp=sharing" target="_blank">
    <img src="demo.gif" width="600" alt="QEC Auto-Filler Demo" style="border-radius:12px;" />
    <br><br>
    <h3>▶️ Click Here to Watch the Full Video Demo with Audio</h3>
    <img src="https://img.shields.io/badge/Play_Full_Video-Google_Drive-06B6D4?style=for-the-badge&logo=google-drive&logoColor=white" alt="Play Video" />
  </a>
  <br><br>
  <p>🔗 Alternate Link: <a href="https://drive.google.com/file/d/1ZMfEJ7VXsgqeUF-6zcu0QusMqxj7bzb2/view?usp=sharing" target="_blank">View Video on Google Drive</a></p>
</div>

---

## ✨ Features

- **One-Click Autofill**: Automatically checks all questionnaire radio buttons with your chosen grade (A, B, C, or D).
- **Floating Web Widget**: Automatically detects survey pages and injects a sleek, dark glassmorphic control widget in the bottom-right corner of the portal page. No need to open the browser extension toolbar.
- **Smart Variance Engine**: Randomly injects adjacent grades (e.g., 90% A, 10% B) to simulate realistic student responses and bypass uniform selection check filters.
- **Auto-Submit Option**: Automatically submits the proforma 500ms after checking the radio buttons, allowing you to cycle through evaluations rapidly.
- **Question-Aware Comments**: Reads each open-ended question (what worked best, key strengths, improvements, same teacher again) and writes a short answer that matches your grade and fits the portal's 100-character limit.
- **Keeps Your Answers**: Ratings you click and comments you type yourself are not overwritten.
- **Safety Checks**: Asks you to choose the subject/teacher first, and never auto-submits while a question is unanswered.

> Generated comments are generic. Please review them and edit anything that does not reflect your own opinion before submitting.

---

## 📋 Compatibility

The extension is fully compatible with the following Air University QEC portal pages:
- **Student Course Evaluation Questionnaire** (`p1.aspx`)
- **Teacher Evaluation Form** (`p10.aspx`)
- **Online Learning Feedback Proforma** (`p10a_learning_online_form.aspx`)

---

## 🚀 Installation Guide (How to download and use)

Since this extension is shared on GitHub and is not listed in the public Chrome Web Store, you can install it manually in **Developer Mode**:

### Step 1: Download the Extension
1. Download the pre-packaged secure release archive: **[qec-survey-autofiller.zip](qec-survey-autofiller.zip)** (click on the file in the list above, then click the download button).
2. Extract/unzip the downloaded `qec-survey-autofiller.zip` archive on your computer. This will create a folder named `qec-survey-autofiller` containing the extension files.

### Step 2: Load it into Google Chrome
1. Open Google Chrome and go to the Extensions page by typing `chrome://extensions/` in the URL search bar.
2. In the top-right corner of the Extensions page, switch **Developer mode** to **ON**.
3. Click the **Load unpacked** button in the top-left corner.
4. Select the **entire extracted folder** (the folder named `qec-survey-autofiller` containing the `manifest.json` file inside it). **Note**: Do not select individual files; you must select and load the *whole folder*.

### Step 3: Run the Auto-Filler
1. Navigate to the Air University QEC Survey System page:
   `https://portals.au.edu.pk/QEC/p1.aspx`
2. You will see a dark floating control panel slide into view in the bottom-right corner.
3. Choose the subject or teacher in the form first (this reloads the page), then select your desired grade, toggle **Smart Variance** or **Auto-Submit** if desired, and click **Fill Survey**.

---

## 🔒 Privacy & Security
- This extension runs **entirely local** in your browser.
- It does not collect, track, store, or transmit any personal data, portal credentials, or web browsing history off your device.
- All configurations are saved locally using the secure `chrome.storage` API.
