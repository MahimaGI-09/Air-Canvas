How to Run

Clone or download the repo
Open air_canvas.html in Google Chrome
Allow camera access when prompted
Wait for "ready ✓" — then start drawing in the air!


No npm, no build step, no dependencies to install. Just open and go.

🛠 Tech Stack

MediaPipe Hands — Google's real-time hand landmark detection
HTML5 Canvas API — dual-layer canvas for persistent drawing
getUserMedia API — webcam access
Vanilla JS — no frameworks

💡 How It Works
The webcam feed is captured and piped into MediaPipe every frame. MediaPipe returns 21 landmark points for each detected hand. Landmark #8 (index fingertip) is used as the brush position. The X coordinate is mirrored to match the flipped video feed. Strokes are drawn onto a separate off-screen canvas that persists between frames, then composited on top of the live video feed every frame via requestAnimationFrame.
📌 Requirements

Google Chrome (recommended) or any Chromium-based browser
A working webcam
Good lighting for best hand detection accuracy
