# ♟️ Any-Angle Chess Broadcast Overlay

A free, offline-capable iOS Safari web app that adds a live, animated 2D chessboard broadcast overlay onto your recorded over-the-board chess videos—with **no ads, no subscriptions, and no server uploads**.

## ✨ Features
- **Any-Angle 4-Point Perspective Calibration:** Tap the 4 corners of your physical chessboard (`a1 → h1 → h8 → a8`) so the app maps skewed side-angle footage into an accurate 8×8 grid.
- **Auto-Sense Move Detection:** Uses legal-move filtering (`chess.js`) and square color-change tracking to detect moves automatically after a hand leaves the board.
- **Smooth Broadcast Animations:** Renders a clean 2D chessboard overlay with smooth sliding piece animations, last-move highlights, and customizable position/size.
- **Manual Override & Timeline:** Tap any square on the interactive board to fix or log moves manually, or tap a move chip to jump to that timestamp in your video.
- **One-Tap Video Export:** Merges your original footage, audio, and animated board overlay into a downloadable video file right on your device.

## 📱 Install on iPhone (iOS Safari)
1. Open your hosted GitHub Pages link in **Safari** on your iPhone.
2. Tap the **Share** button (square with an upward arrow) at the bottom of the screen.
3. Scroll down and tap **Add to Home Screen**.
4. Launch **ChessVisionOverlay** from your Home Screen like a native app.

## 🎥 How to Use
1. **Load Video:** Tap **Load Video** and choose a chess game recording from your Photos library (keep the phone steady while filming so the board stays in one spot).
2. **Calibrate Corners:** Tap **Mark 4 Corners** and tap the 4 corners of the physical board in order: `a1` (White left), `h1` (White right), `h8` (Black right), `a8` (Black left).
3. **Position Overlay:** Use the **Overlay X**, **Overlay Y**, and **Overlay Size** sliders to place the digital board cleanly between the players.
4. **Sync Moves:** Toggle **Auto-Sense: ON** and press **Play** (or tap moves manually on the interactive board below as they happen).
5. **Export:** Tap **Export Final Video** and wait for the render to finish before saving from your iPhone Downloads/Files.

## 🛠️ Built With
- Vanilla HTML5, CSS3, and JavaScript (`<canvas>` + `MediaRecorder` API)
- [chess.js](https://github.com/jhlywa/chess.js) for legal move validation
