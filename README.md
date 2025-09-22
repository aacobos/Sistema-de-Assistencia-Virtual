# 🤖 Assistente Virtual com Python

Este projeto implementa um sistema de assistência virtual utilizando **Processamento de Linguagem Natural (PLN)**.  
O assistente é capaz de **ouvir comandos de voz**, **responder em áudio** e executar algumas ações automatizadas.

## 🔧 Funcionalidades
- 🎤 **Speech-to-Text**: converte fala em texto (via `SpeechRecognition` + `PyAudio`)  
- 🔊 **Text-to-Speech**: converte texto em fala (via `pyttsx3` ou `gTTS`)  
- 🔎 Executa ações por comando de voz, como:
  - Pesquisar no **Wikipedia**
  - Abrir vídeos no **YouTube**
  - Localizar estabelecimentos próximos

## 📦 Requisitos
Crie um ambiente virtual e instale as dependências:

```bash
pip install gTTS SpeechRecognition pyaudio pyttsx3 wikipedia pywhatkit
