# Speech Recognition Web Application

This project is a **Speech Recognition and Emotion Detection Web App** built with **Flask**. 
It allows users to upload or record speech audio, process it through trained deep learning models, 
and predict the corresponding class (such as emotion).

---

## 🚀 Features
- Web-based interface built with Flask (`app.py` + `templates/index.html`)
- Pre-trained deep learning models (`.h5` files) for speech recognition/emotion classification
- Label encoding with `label_encoder.pkl`
- Sample audio files included for testing
- Requirements file for easy environment setup

---

## 📂 Project Structure
```
speech_recognization/
  ├── speech_recognization/
  │   ├── app.py                 # Main Flask app
  │   ├── best_model.h5          # Pre-trained model
  │   ├── final_model.h5         # Another trained model
  │   ├── improved_model.h5      # Improved model version
  │   ├── model2.h5              # Secondary model
  │   ├── label_encoder.pkl      # Label encoder for class mapping
  │   ├── OAF_back_angry.wav     # Sample audio file (angry)
  │   ├── OAF_back_sad.wav       # Sample audio file (sad)
  │   ├── uploaded_audio.wav     # Placeholder for user-uploaded audio
  │   ├── requirements.txt       # Python dependencies
  │   └── templates/
  │       └── index.html         # Frontend template
```

---

## 🛠 Installation & Setup

1. **Clone the repository**
   ```bash
   git clone <repo_url>
   cd speech_recognization/speech_recognization
   ```

2. **Create a virtual environment**
   ```bash
   python -m venv venv
   source venv/bin/activate   # On Linux/Mac
   venv\Scripts\activate    # On Windows
   ```

3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

4. **Run the Flask app**
   ```bash
   python app.py
   ```

5. Open your browser and go to:
   ```
   http://127.0.0.1:5000/
   ```

---

## 🎤 Usage
- Upload or record a `.wav` audio file through the web interface.
- The model will process the input and return the predicted label (emotion/speech class).
- Example test files are included (`OAF_back_angry.wav`, `OAF_back_sad.wav`).

---

## 📦 Dependencies
Dependencies are listed in `requirements.txt`. Common ones include:
- Flask
- TensorFlow / Keras
- NumPy
- Scikit-learn
- Librosa

Install them with:
```bash
pip install -r requirements.txt
```

---

## 📌 Notes
- Multiple models (`.h5` files) are provided. You can switch between them in `app.py`.
- The project is structured for extension — new models can be added easily.
- Ensure your audio input is in `.wav` format for best results.

---

## 🤝 Contributing
Feel free to fork this repo, create new features, or improve the models.

---

## 📄 License
This project is licensed under the MIT License.
