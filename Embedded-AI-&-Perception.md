# Embedded AI & Perception

A standout capability of **ros2_4_naoOS** is running modern Machine Learning and AI models **directly onboard the robot's 32-bit Intel Atom CPU** without relying on an external GPU workstation or cloud APIs.

This enables fully autonomous, low-latency human-robot interaction even in Wi-Fi-denied environments.

---

## 1. Vosk & Kaldi Offline Speech Recognition (ASR)

Pepper and NAO are equipped with a 4-microphone array. Standard cloud ASR services introduce high latency and fail without internet. **ros2_4_naoOS** includes **Kaldi** and **Vosk-api** compiled specifically with **OpenBLAS targeting Intel Atom CPUs**.

### Architecture:
* **Audio Source**: Real-time 16 kHz 16-bit mono stream from NAOqi's `ALAudioDevice`.
* **Inference Engine**: Vosk C-API + Python 3.11 bindings.
* **Acoustic / Language Models**: Optimized Small English models (~40 MB RAM footprint).

### Python Example: Real-Time Offline Speech-to-Text
Save this script as `test_asr.py` inside the prefix shell on Pepper:

```python
import sys
import json
import qi
from vosk import Model, KaldiRecognizer

class PepperASR(object):
    def __init__(self, session, model_path="/home/nao/.local/share/vosk-model-small-en-us"):
        self.session = session
        self.audio_service = session.service("ALAudioDevice")
        self.model = Model(model_path)
        self.recognizer = KaldiRecognizer(self.model, 16000)

    def process_remote(self, nbOfChannels, nbrOfSamplesByChannel, aTimeStamp, buffer):
        """Callback receiving raw PCM audio chunks from ALAudioDevice"""
        # Convert buffer to bytes
        audio_data = bytes(buffer)
        if self.recognizer.AcceptWaveform(audio_data):
            res = json.loads(self.recognizer.Result())
            if res.get("text"):
                print(f"[Recognized]: {res['text']}")
        else:
            partial = json.loads(self.recognizer.PartialResult())
            if partial.get("partial"):
                print(f"[Hearing]: {partial['partial']}", end="\r")

if __name__ == "__main__":
    app = qi.Application(sys.argv)
    app.start()
    asr = PepperASR(app.session)
    print("Vosk ASR initialized successfully on Atom CPU.")
```

---

## 2. Text-to-Speech (TTS)

You can synthesize speech onboard using multiple methods:

### Via CLI Alias:
```bash
say "Welcome! I am fully running ROS 2 Humble onboard."
```

### Direct QiCall:
```bash
qicli call ALTextToSpeech.say "Hello, nice to meet you!"
```

### Via Python:
```python
import qi

session = qi.Session()
session.connect("tcp://127.0.0.1:9559")
tts = session.service("ALTextToSpeech")

# Set volume (0.0 to 1.0) and language
tts.setVolume(0.8)
tts.setLanguage("English")
tts.say("My internal systems are operating at peak efficiency.")
```

---

## 3. Deep Learning with ONNX Runtime (1.15.1)

The sysroot includes an optimized 32-bit x86 wheel for **ONNX Runtime 1.15.1**, utilizing SSE and SSE4.1 SIMD vectorization.

### Supported Models:
* Lightweight Object Detectors: **YOLOv8-nano (320x320)**, **MobileNet-SSD**.
* Facial Recognition & Embeddings: **MobileFaceNet**, **FaceNet**.
* Image Classification: **MobileNetV3-Small**, **ShuffleNetV2**.

### Python Example: Running ONNX Inference
```python
import numpy as np
import onnxruntime as ort

# Check available execution providers (CPUExecutionProvider)
print("ONNX Providers:", ort.get_available_providers())

# Initialize session
session = ort.InferenceSession("mobilenetv2_nano.onnx", providers=['CPUExecutionProvider'])

input_name = session.get_inputs()[0].name
output_name = session.get_outputs()[0].name

# Generate dummy image tensor [Batch, Channels, Height, Width]
dummy_input = np.random.randn(1, 3, 224, 224).astype(np.float32)

# Run inference
outputs = session.run([output_name], {input_name: dummy_input})
print("Inference completed. Output shape:", outputs[0].shape)
```

---

## 4. TensorFlow Lite Runtime (2.16.0)

For edge models optimized for microcontrollers and mobile CPUs, `tflite_runtime-2.16.0` is pre-installed.

### Python Example:
```python
import tflite_runtime.interpreter as tflite
import numpy as np

# Load TFLite model
interpreter = tflite.Interpreter(model_path="model_quantized.tflite")
interpreter.allocate_tensors()

input_details = interpreter.get_input_details()
output_details = interpreter.get_output_details()

input_data = np.array(np.random.random_sample(input_details[0]['shape']), dtype=np.float32)
interpreter.set_tensor(input_details[0]['index'], input_data)

interpreter.invoke()
output_data = interpreter.get_tensor(output_details[0]['index'])
print("TFLite output array:", output_data)
```

---

## 5. Natural Language Processing (spaCy 3.7.4)

The environment includes **spaCy 3.7.4** compiled against a generic BLIS backend along with the `en_core_web_sm` English language model. This is used for understanding commands spoken to the robot.

### Extracting Intent & Named Entities:
```python
import spacy

nlp = spacy.load("en_core_web_sm")

command = "Pepper, please go to the living room and fetch a can of soda for John."
doc = nlp(command)

print("Tokens & Parts of Speech:")
for token in doc:
    if token.dep_ in ("ROOT", "dobj", "pobj"):
        print(f"  {token.text:<10} -> {token.dep_:<8} (Head: {token.head.text})")

print("\nNamed Entities:")
for ent in doc.ents:
    print(f"  {ent.text:<15} [{ent.label_}]")
```

Output:
```text
Tokens & Parts of Speech:
  go         -> ROOT     (Head: go)
  room       -> pobj     (Head: to)
  can        -> dobj     (Head: fetch)
  soda       -> pobj     (Head: of)
  John       -> pobj     (Head: for)

Named Entities:
  living room     [LOC]
  John            [PERSON]
```

## 6. Periodic Perception Services

The helper script `~/.local/share/scripts/vision_services.sh` demonstrates querying ROS perception services:

```bash
# Start background polling of vision services
vision_services
```

It queries detection services for objects and human postures:
* Object detection services (identifying common objects such as bottles, cups, bowls, cutlery).
* Person features & posture detection services (detecting human poses such as standing, sitting, waving up to 5 meters away).
