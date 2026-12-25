# 🐍 AeroSnake - AR Gesture Snake

A colorful, client-side **3D snake game** that you can steer with your **index finger**, your **mouse**, or your **keyboard**. It features **low-poly graphics**, **webcam hand tracking**, **generated music**, and **Dark / Light mode**.

This game is perfect for casual players, students, and developers who want to explore gesture controls and 3D graphics in the browser.

---

# 🎮 AeroSnake Game

This project is a browser game with the following functionality:

- Supports **three control modes**: Hand Gestures, Cursor Follow, and Arrow Keys / WASD.
- **AR camera mode** that places the game over your mirrored webcam view.
- **Low-poly 3D graphics** built with Three.js.
- **Hand tracking** powered by MediaPipe Hands.
- **Music and sound effects** generated with the Web Audio API.
- Best score and theme saved in **Browser LocalStorage**.
- Animated landing page with **Dark / Light mode**.

---

## ✅ Key Features

- ✔️ Steer the snake by pointing your index finger
- ✔️ Rainbow 3D snake, spinning gems and burst effects
- ✔️ Five music tracks that change every 20 points
- ✔️ Milestone celebrations every 100 points
- 🔁 Hand tracking restarts automatically if it stalls
- 💾 Personal best saved on your device
- 🎨 Vibrant Dark Mode & clean Light Mode
- 📱 Responsive layout with mouse and touch support

---

## 🧠 Why This Game?

AeroSnake goes beyond the classic snake game by focusing on **hands-free, interactive play**:

- **Gesture Control**  
  Your webcam and index finger become the controller.
- **Privacy Focused**  
  No accounts and no game server. Camera frames are processed in your browser.
- **Fair Controls**  
  The snake waits when your hand leaves the camera view.
- **Simple Codebase**  
  The whole game lives in a single `index.html` file with no build step.

---

## 💡 Use Cases

- Casual gaming and quick breaks
- Interactive demos at college or tech events
- Demonstrating:
  - Computer vision in the browser
  - 3D rendering with Three.js
  - Web Audio API
  - Web Storage (LocalStorage)

---

## 🧪 How It Works

1. Click **Play Game** on the landing page.
2. Choose a control mode:
   - Hand Gestures (AR), or
   - Cursor Follow, or
   - Arrow Keys
3. Wait for the **3-2-1 countdown**.
4. Eat gems to earn **+5 points** each and grow longer.
5. Avoid the **walls** and your **own body**.
6. Press **Space** or click **Pause** to take a break.
7. Use the **Light / Dark** button to switch themes.

> The game is **endless** by default. Set `winScore: 100` in the settings to play a 100-point challenge.

---

## ⚡ Future Enhancements

**Game Expansion – Work in Progress** 🔧🛠️

AeroSnake is evolving!

Planned additions include:

- Obstacles and difficulty levels
- Power-ups
- Online leaderboard

Stay tuned 🚀

---

## 📜 License

This project is licensed under the **MIT License**.  
See the `LICENSE` file for details.

---

## 💻 Installation & Usage

### 1. Download or Clone the Project

**Option A – Download ZIP**

1. Go to the [AeroSnake GitHub Repository](https://github.com/Ashok-777/AeroSnake)
2. Click **Code → Download ZIP**
3. Extract the ZIP to a folder on your computer

**Option B – Clone with Git**

```bash
git clone https://github.com/Ashok-777/AeroSnake.git
cd AeroSnake
```

## 2. Open the Project

1. Inside the project folder, locate the `index.html` file.
2. Double-click `index.html` **or** right-click → **Open with** → choose a modern browser (Chrome or Edge recommended).

> ✅ An internet connection is needed to load Three.js and MediaPipe. If the camera does not start, use a local server.

## 3. Optional: Run via Local Server

Using a local server is recommended for camera mode and development:

```bash
# Install live-server globally (requires Node.js)
npm install -g live-server

# Start the server in the project folder
live-server
```

The project will open automatically in your browser and reload on changes.

---

## 4. How to Use:

**Controls**

| Mode | How to steer |
|---|---|
| Hand Gestures | Point your index finger at the webcam |
| Cursor Follow | Move your mouse, or touch and drag |
| Arrow Keys | Arrow keys or WASD |

**Tips for Hand Gestures**

- Allow camera access when the browser asks
- Use good lighting and a plain background
- Keep your whole hand inside the camera view

---

## Repository

 **GitHub Repository:** [AeroSnake](https://github.com/Ashok-777/AeroSnake)

---

## 🚀 Deployment

**Live Demo:** [https://aerosnake.vercel.app/](https://aerosnake.vercel.app/)


---


<p align="center">
  © <a href="https://github.com/Ashok-777" target="_blank">Ashok-777</a> | Crafted with ❤️ and curiosity
</p>
