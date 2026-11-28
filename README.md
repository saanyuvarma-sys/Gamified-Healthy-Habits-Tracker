# 🎯 Gamified Healthy Habits Tracker

![C](https://img.shields.io/badge/C-00599C?style=for-the-badge&logo=c&logoColor=white)
![Gamification](https://img.shields.io/badge/Style-Gamified%20CLI-22C55E?style=for-the-badge)

> *"Just one more scroll on Instagram..."* → **Tracker:** *"Do 5 squats first!"* 🏋️‍♀️💀

<p align="center">
  <img src="https://api.memegen.link/images/two-buttons/Open_Instagram_immediately/Do_5_squats_for_5_points.png" width="320" alt="Cat typing fast" />
</p>

---

## 🚀 Detailed Project Overview

Implemented in C (`Health tracker`), **Gamified Healthy Habits Tracker** turns everyday wellness into a fun, bite-sized game right inside the terminal. Instead of boring checklists, it challenges users with quick daily micro-habits, waits for them to complete the task with an interactive timer prompt, and rewards them with points to build long-term consistency.

## ✨ Key Features

- 💧 **7 Built-in Micro-Challenges**:
  1. Drink 1 extra glass of water 💧
  2. Do 5 squats before opening Instagram 🏋️‍♀️
  3. Take a 1-minute meditation break 🧘‍♀️
  4. Walk to the kitchen before grabbing a snack 🚶‍♀️
  5. Go for a 5-minute walk 🚶‍♀️
  6. Smile at yourself in the mirror 😄
  7. Stretch your arms for 2 minutes 💪
- ⏱️ **Interactive Completion Timer** — `miniChallengeTimer()` pauses until you press `ENTER` upon finishing.
- 🏆 **Points & Motivation System** — Awards `+5` points per completed mini-challenge with celebratory feedback.

## 📁 Repository Contents

- `Health tracker` — C source code
- `LICENSE` — Repository license

## ▶️ Compile & Run

```bash
gcc -x c "Health tracker" -o health_tracker
./health_tracker
```