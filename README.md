<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:F7971E,100:FFD200&height=200&section=header&text=Automatic%20Paneer%20Machine&fontSize=42&fontColor=ffffff&desc=Milk%20in%20%E2%80%A2%20Fresh%20paneer%20out&descAlignY=72&descSize=18&animation=fadeIn" width="100%" alt="Automatic Paneer Machine banner"/>

### 🧀 The traditional paneer-making process — heat, curdle, drain, press — fully automated.

![Arduino](https://img.shields.io/badge/Arduino-00878F?style=for-the-badge&logo=arduino&logoColor=white)
![C++](https://img.shields.io/badge/Arduino%20C%2B%2B-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)
![Relays](https://img.shields.io/badge/6--channel%20relays-F7971E?style=for-the-badge)
![Servo](https://img.shields.io/badge/Servo%20stirrer-444444?style=for-the-badge)

![Domain](https://img.shields.io/badge/domain-food%20process%20automation-FFD200?style=flat-square)

</div>

---

## 📌 At a glance

> Making paneer by hand means watching hot milk, adding vinegar at the right moment, draining the curd and pressing it — a slow, repetitive job. This machine runs the **whole sequence automatically**: an **Arduino** switches a heater, valves and a pressing motor through **relays** in a timed sequence, with a **servo** stirring the milk and a **green indicator lamp** telling the operator when to add vinegar.

---

## 🔄 The process

```mermaid
flowchart TD
    A[🔥 Heater ON + stirring] --> B[🟢 Lamp: add vinegar]
    B --> C[⏳ Milk curdles]
    C --> D[🚰 Valve opens — curd drains to the press]
    D --> E[🔥 Heater OFF]
    E --> F[⬇️ Press down · ⬆️ lift — 1st press]
    F --> G[⬇️ Press down · ⬆️ lift — 2nd press]
    G --> H[🚰 Valve closes]
    H --> I[🧀 Paneer ready]
```

---

## 🔌 Hardware

| Relay | Arduino pin | Controls |
|:---:|:---:|---|
| 1 | D2 | 🔥 Heater |
| 2 | D3 | 🟢 Indicator lamp (add vinegar) |
| 3 | D4 | 🚰 Valve close |
| 4 | D5 | 🚰 Valve open |
| 5 | D6 | ⬇️ Press down |
| 6 | D7 | ⬆️ Press up |
| — | D10 | 🌀 Servo stirrer |

---

## 💻 Code

[`Paneer_making_machine.ino`](Paneer_making_machine.ino) — the whole recipe is a timed relay sequence (relays are active-LOW):

```cpp
digitalWrite(relay1, LOW);   // heater on
myservo.write(360);          // start stirring
delay(5000);                 // heat milk
digitalWrite(relay2, LOW);   // lamp: add vinegar now
delay(2000);
digitalWrite(relay2, HIGH);
delay(5000);                 // milk curdles
digitalWrite(relay4, LOW);   // open valve → curd drains
...
digitalWrite(relay5, LOW);   // press paneer
```

> ⏱️ The delays in the sketch are shortened for demonstration — real heating takes several minutes.

---

## 🧠 What I learned

- 🏭 **Sequential process control** — turning a manual recipe into a reliable machine sequence
- ⚡ **Relay switching** of a heater, valves and a motor from one controller
- 🔧 **Mechanical integration** — valves, a press and a heater working together

---

<div align="center">

### 👋 Built by **Ajay Arjun Mannolkar**
[![Portfolio](https://img.shields.io/badge/Portfolio-technolkar.github.io-F7971E?style=for-the-badge&logo=githubpages&logoColor=white)](https://technolkar.github.io)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-ajaymannolkar-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/ajaymannolkar)
[![YouTube](https://img.shields.io/badge/YouTube-TECHNOL%20KAR-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://www.youtube.com/@TechnolkarInnovations)

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:FFD200,100:F7971E&height=100&section=footer" width="100%"/>

</div>
