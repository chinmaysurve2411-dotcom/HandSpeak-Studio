# HandSpeak-Studio
this is a website created specially for people who wnat to learn sign language for themselves or their fellowmates 


# ✋ HandSpeak Studio

### Your hands. More ways to say it.

HandSpeak Studio is a beginner-friendly American Sign Language (ASL) learning website designed to make learning sign language interactive, simple, and accessible.

Explore ASL vocabulary, learn fingerspelling, practice hand gestures, test your knowledge, and experiment with live camera-based gesture recognition — all in one place.

## 🌟 Features

- **Learn ASL Basics:** Explore fundamental ASL concepts, greetings, and everyday expressions.
- **Sign Library:** Browse 100+ reference entries, including the ASL alphabet (A–Z), numbers (0–20), vocabulary, and everyday hand symbols.
- **Live Gesture Recognition:** Use your camera to recognize seven predefined hand gestures.
- **Review Cards:** Practice beginner vocabulary using interactive flashcards.
- **Quick Quiz:** Test your knowledge with a seven-gesture quiz.
- **Conversation Practice:** Participate in guided conversations using hand gestures.
- **Exhibition Mode:** Use a simplified interface for demonstrations and presentations.
- **Responsive Design:** Enjoy a clean interface on desktop, tablet, and mobile devices.

## 🛠️ Technologies Used

| Technology         | Purpose                       |
| ------------------ | ----------------------------- |
| HTML5              | Website structure             |
| CSS3               | Styling and responsive layout |
| JavaScript         | Interactive functionality     |
| MediaPipe          | Hand gesture recognition      |
| WebRTC             | Camera access                 |
| Browser Speech API | Text-to-speech                |
| Clipboard API      | Copy recognized text          |

## 🚀 Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/YOUR-USERNAME/HandSpeak.git
```

### 2. Open the project

Navigate to the project directory:

```bash
cd HandSpeak
```

### 3. Run the website

Rename your uploaded HTML file to `index.html` and open it using a local development server.

For example, with VS Code, install the Live Server extension and select **Open with Live Server**.

Alternatively, run:

```bash
python -m http.server 8000
```

Then visit:

```text
http://localhost:8000
```

### 4. Camera Permissions

To use live gesture recognition:

- Allow camera access when prompted.
- Use HTTPS or localhost.
- Ensure your browser supports camera access.
- Maintain a stable internet connection to load the MediaPipe model and required resources.

## 🤟 Supported Live Gestures

The current gesture recognition model supports seven predefined gestures:

| Gesture        | Meaning    |
| -------------- | ---------- |
| 👋 Open Palm   | Hello      |
| 👍 Thumbs Up   | Yes        |
| 👎 Thumbs Down | No         |
| ✌️ Victory     | Peace      |
| ☝️ Pointing Up | I / Me     |
| ✊ Closed Fist  | Stop       |
| 🤟 I Love You  | I Love You |

## 🔐 Master Control Integration

HandSpeak includes a Master Control permission integration.

Interactive actions can request approval through the Master Control interface. A standalone demonstration also includes a Station Code verification option.

The website can operate as a standalone HTML page, although Master Control approval requires the corresponding external Master Control application.

## 🌐 Deployment on GitHub Pages

You can host HandSpeak Studio for free using GitHub Pages.

1. Create a new repository on GitHub.
2. Upload your website file.
3. Rename `Handspeak(1).html` to `index.html`.
4. Open your repository's **Settings**.
5. Navigate to **Pages**.
6. Under Build and deployment, select **Deploy from a branch**.
7. Select the `main` branch and `/ (root)` folder.
8. Click **Save**.

Your website will be available at:

```text
https://YOUR-USERNAME.github.io/HandSpeak/
```

## ⚠️ Important Note About Accuracy

HandSpeak Studio is an educational ASL learning companion, not a complete sign-language translator.

The live camera feature recognizes only seven predefined gestures and maps them to English words.

American Sign Language is a complete natural language with its own grammar and linguistic structure. The gesture recognition feature should be treated as an experimental demonstration rather than a substitute for real ASL communication or qualified instruction.

## 🎯 Project Purpose

The goal of HandSpeak Studio is to encourage awareness of sign language, introduce beginners to ASL vocabulary, and demonstrate how browser-based computer vision can make learning more interactive.

## 👨‍💻 Author

Chinmay Surve

Created with the goal of making sign language learning more engaging, accessible, and interactive.

---

⭐ If you find this project interesting, consider giving the repository a star!

**HandSpeak Studio — Your hands. More ways to say it.**

