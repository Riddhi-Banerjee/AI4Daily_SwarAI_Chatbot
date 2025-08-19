AI4Daily_SwarAI_Chatbot
A lightweight PyTorch + Torchaudio pipeline for Mozilla Common Voice. Includes metadata parsing, audio loading, MFCC feature extraction, and transcript alignment. Ideal for speech tasks like ASR, accent detection, or emotion analysis. Clear, reproducible, and Colab-friendly.
Common Voice PyTorch Pipeline
Team Members : Riddhi Banerjee , Bedita Swarnakar
A lightweight pipeline using PyTorch + Torchaudio for working with [Mozilla Common Voice](https://commonvoice.mozilla.org/).  
It includes metadata parsing, audio loading, MFCC feature extraction, and transcript alignment — making it a starting point for ASR, accent detection, or emotion analysis.

---

Features
- Parse Common Voice metadata (CSV → DataFrame)
- Load `.mp3` audio with Torchaudio
- Extract MFCC features
- Access transcript text for training
- Colab-friendly, reproducible

---

Installation
```bash
git clone https://github.com/Riddhi-Banerjee/common-voice-pytorch.git
cd common-voice-pytorch
pip install -r requirements.txt
