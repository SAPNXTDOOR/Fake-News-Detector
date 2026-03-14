# 📰 Fake News Detector

An AI-powered **Fake News Detection application** that verifies news using both **online APIs and offline machine learning models**.

The system allows users to input news as **text or images** and receive a credibility verdict.

It is designed to work even **without internet connectivity**, making it useful in low-connectivity environments and for privacy-focused users.

---

# 🚀 Features

## Three Detection Modes

### 1️⃣ Online Mode
- Sends news content to the **Grok API** for verification
- Uses powerful cloud AI models
- Requires internet connection

### 2️⃣ Offline Mode
- Uses a **locally trained machine learning model**
- Runs completely offline using **Ollama / local LLM**
- Ensures privacy and fast response

### 3️⃣ Hybrid Mode
- Combines **local analysis + Grok API verification**
- Improves accuracy by cross-checking results

---

# 📥 Input Methods

Users can verify news using:

- 📝 **Text Input** – Paste or type news content
- 🖼 **Image Input** – Upload screenshots or images containing news

Images are processed using **OCR** to extract the text before analysis.

---

# 🧠 AI Model

The offline detection model was trained on:

- **10,000 total samples**
- **5,000 Fake News**
- **5,000 Real News**

The dataset contains verified news sources and misinformation examples.

---

# 🏗 System Architecture

```
User Input
   │
   ├── Text Input
   │
   └── Image Input
         │
         └─ OCR Processing
                │
                ▼
          Detection Engine
                │
      ┌─────────┼─────────┐
      │         │         │
   Online     Offline    Hybrid
   (Grok)   (Local LLM)  (Both)
      │         │         │
      └─────────┴─────────┘
                │
                ▼
           Final Verdict
```

---

# 📊 Output

The system provides:

- ✔ **Real / Fake verdict**
- 📉 **Confidence score**
- 🧾 **Explanation for the decision**

---

# 🛠 Technologies Used

- Python
- Machine Learning
- Ollama (Local LLM)
- Grok API
- OCR for image text extraction
- NLP models for classification

---

# 💻 Installation

### Clone the repository

```bash
git clone https://github.com/yourusername/fake-news-detector.git
cd fake-news-detector
```

### Install dependencies

```bash
pip install -r requirements.txt
```

### Run the application

```bash
python main.py
```

---

# 📁 Project Structure

```
fake-news-detector
│
├── dataset
│   ├── fake
│   └── real
│
├── models
│   └── trained_model
│
├── src
│   ├── online_detector.py
│   ├── offline_detector.py
│   ├── hybrid_detector.py
│   └── ocr_module.py
│
├── main.py
├── requirements.txt
└── README.md
```

---

# 🔒 Privacy

Offline mode ensures that **user data never leaves the device**, making the application suitable for verifying sensitive information.

---

# 🔮 Future Improvements

Planned features:

- 🎙 Voice input support
- 🔊 Voice output for visually impaired users
- 📱 Mobile application version
- 🌍 Multi-language support
- 📊 Improved misinformation detection models

---

# 🤝 Contributing

Contributions are welcome.

1. Fork the repository
2. Create a new branch
3. Commit your changes
4. Submit a Pull Request

---

# 📜 License

This project is licensed under the **MIT License**.
