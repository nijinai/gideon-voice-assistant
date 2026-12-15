# 🎙️ GIDEON — Smart Offline Voice Assistant

A compact **offline AI voice assistant** on a **Raspberry Pi 5**. It listens to a spoken question, transcribes it with **Whisper**, generates an answer with a locally hosted **TinyLlama** LLM, and speaks the reply with **eSpeak-NG** through a Bluetooth speaker — **with no internet and no cloud**, so your voice never leaves the device.

> Project Expo 2026 — Department of Electronics and Communication Engineering, Christ College of Engineering, Irinjalakuda (Autonomous)

**Team:** Sween Joshy, Nijin Sreeni, Anjani Bastin, Albert Shony, Thejas Wilson, Maria Jasmine George
**Guide:** Ms. Sreelekha T, Assistant Professor, Christ College of Engineering

---

## ✨ Highlights

- 🔒 **Fully offline & private** — speech recognition, language model and speech synthesis all run on the Pi
- 🗣️ **Real-time voice interaction** — text shown on screen while the answer is spoken
- 💸 **Low-cost, portable** — a Raspberry Pi 5, a USB webcam microphone and a Bluetooth speaker
- 🧩 **Modular pipeline** — each stage can be swapped (different STT model, LLM or voice)

## 🔄 How it works

```
 User ─► USB mic ─► Record audio ─► Whisper (speech → text)
                                         │
                                         ▼
                              Assistant controller
                                         │
                                         ▼
                      TinyLlama LLM (llamafile server, local)
                                         │
                                         ▼
                              Assistant controller
                                         │
                                         ▼
                        eSpeak-NG (text → speech) ─► Bluetooth speaker
```

1. Voice is captured through a USB webcam microphone and recorded with system audio tools (ALSA).
2. **Whisper** converts the recording to text.
3. The text is sent to **TinyLlama**, served locally through a **llamafile** server, which generates the reply.
4. The reply is shown on the monitor and converted to speech by **eSpeak-NG**.
5. Audio plays through a Bluetooth speaker. Streaming the response improves responsiveness.

## 🔧 Hardware & software

| Hardware | Software |
|---|---|
| Raspberry Pi 5 | Raspberry Pi OS (64-bit) |
| USB webcam (microphone input) | Python |
| Bluetooth speaker | OpenAI Whisper (speech recognition) |
| microSD card | TinyLlama via llamafile server (local LLM) |
| Monitor + keyboard (setup only) | eSpeak-NG (text-to-speech), ALSA audio |

## 📊 Results

- Accurate speech-to-text for clear speech
- Relevant, context-aware answers generated locally
- Clear spoken output over Bluetooth
- Responses within an acceptable delay for everyday interaction

**Limitations:** slower than cloud assistants (CPU-bound), limited memory, and audio device setup can be fiddly.

## 🔭 Future work

Wake-word detection · more natural voice synthesis · conversation memory · smart-home control · vision support · GUI

## 📁 Repository contents

```
gideon-voice-assistant/
├── docs/
│   ├── abstract.pdf    # Project abstract, methodology, results
│   └── poster.pdf      # Project Expo 2026 poster
└── README.md
```

> 📝 This repository currently documents the project. The assistant's source code is not included yet.

## 📚 References

1. A. Radford et al., "Whisper: Robust Speech Recognition via Large-Scale Weak Supervision," OpenAI Technical Report, 2022.
2. H. Touvron et al., "LLaMA: Open and Efficient Foundation Language Models," Meta AI Research, 2023.
3. G. Gerganov, "llama.cpp: Inference of LLaMA Model in Pure C/C++," GitHub, 2023.

## 👨‍💻 Author

**Nijin Sreeni** — B.Tech Electronics & Communication Engineering, Christ College of Engineering (KTU)

- 🌐 Portfolio: [nijinai.github.io/nijinsreeni.github.io](https://nijinai.github.io/nijinsreeni.github.io/)
- 💼 LinkedIn: [linkedin.com/in/nijinsreeni](https://www.linkedin.com/in/nijinsreeni)
- 🐙 GitHub: [github.com/nijinai](https://github.com/nijinai)
