# 📱 Termux Üzerinde AI Ajan & GitHub Projeleri Çalıştırma Rehberi

Bu rehber, Android telefonda Termux kullanarak AI ajanları çalıştırmak ve GitHub projelerini yönetmek için adım adım talimatlar içerir.

## 🚀 Amaç

Bu rehber ile şunları yapabileceksin:

- Android telefonda Termux kurmak
- Python ortamı hazırlamak
- GitHub projelerini klonlamak ve çalıştırmak
- OpenAI / yerel AI ajan çalıştırmak
- Basit bir AI agent sistemi kurmak
- Hataları çözmek

---

## 🧰 1. Termux Kurulumu

### 📥 Termux İndir

Play Store sürümü eski olduğu için kullanma.

👉 F-Droid üzerinden indir: [https://f-droid.org/packages/com.termux/](https://f-droid.org/packages/com.termux/)

### 🔧 İlk Kurulum

Termux'u aç ve şunları yaz:

```bash
pkg update && pkg upgrade -y
```

Temel araçları kur:

```bash
pkg install git python clang cmake curl wget nano -y
```

---

## 🐍 2. Python Ortamı Kurulumu

Virtual environment oluştur:

```bash
python -m venv ai
```

Aktifleştir:

```bash
source ai/bin/activate
```

pip'i güncelle:

```bash
pip install --upgrade pip
```

---

## 🤖 3. AI Ajan Kurulumu (OpenAI API ile)

### Gerekli Paket

```bash
pip install openai
```

### 🔑 API Key Ayarlama

```bash
export OPENAI_API_KEY="BURAYA_KEYİNİ_YAZ"
```

Kalıcı yapmak için:

```bash
echo 'export OPENAI_API_KEY="BURAYA_KEYİNİ_YAZ"' >> ~/.bashrc
source ~/.bashrc
```

### 🧠 Basit AI Ajan Kodu

`agent.py` oluştur:

```bash
nano agent.py
```

İçine koy:

```python
from openai import OpenAI

client = OpenAI()

while True:
    user_input = input("Sen: ")

    if user_input == "exit":
        break

    response = client.responses.create(
        model="gpt-4.1-mini",
        input=user_input
    )

    print("AI:", response.output_text)
```

Çalıştır:

```bash
python agent.py
```

---

## 🧩 4. GitHub Projesi Çalıştırma

### Repo Klonlama

```bash
git clone https://github.com/KULLANICI/PROJE.git
cd PROJE
```

### Requirements Yükleme

```bash
pip install -r requirements.txt
```

### Çalıştırma

```bash
python main.py
```

---

## 🤖 5. Gelişmiş AI Ajan (Basit Otomasyon)

**Amaç:** AI'ye görev ver → kod yazsın → cevap üretsin

```bash
pip install openai
```

`agent_loop.py`:

```python
from openai import OpenAI

client = OpenAI()

task = "Bir Python dosyası yaz: dosya isimlerini listeleyen script"

response = client.responses.create(
    model="gpt-4.1-mini",
    input=task
)

print(response.output_text)
```

---

## 🧠 6. Offline (İnternetsiz) AI Ajan

### llama.cpp Kurulumu

```bash
pkg install git clang cmake
git clone https://github.com/ggerganov/llama.cpp
cd llama.cpp
```

### Build

```bash
make
```

### Model İndir (GGUF)

Örnek modeller:

- Phi-3 Mini
- Qwen 2.5 1.5B
- Gemma 2B

### Çalıştırma

```bash
./main -m model.gguf -p "Merhaba"
```

---

## ⚙️ 7. Sık Karşılaşılan Hatalar

**❌ pip install error**

```bash
pkg install clang python-dev
```

**❌ git çalışmıyor**

```bash
pkg install git
```

**❌ permission denied**

```bash
chmod +x script.py
```

**❌ venv activate olmuyor**

```bash
source ai/bin/activate
```

---

## 🔥 8. Gelişmiş Fikirler

Bunları da yapabilirsin:

- 🤖 AutoGPT benzeri ajan
- 🧠 LangChain chatbot
- 🧑‍💻 GitHub otomatik kod yazan bot
- 📂 Dosya yöneten AI
- 🌐 Web scraping yapan ajan

---

## 🧭 9. Önerilen Proje Yapısı

```
ai-project/
│
├── agent.py
├── tools/
├── memory/
├── requirements.txt
└── README.md
```

---

## 📄 Lisans

Bu proje kişisel kullanım ve öğrenme amaçlı hazırlanmıştır.
