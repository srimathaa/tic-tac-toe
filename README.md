Multiplayer Tic Tac Toe

A real-time multiplayer Tic Tac Toe game built with Node.js, Express, and Socket.IO. Matchmaking pairs two players automatically, moves are validated server-side, and the winning line is highlighted live.

✨ Features
Real-time gameplay — moves sync instantly between both players via WebSockets (Socket.IO)
Automatic matchmaking — click "Find Match" to be paired with the next available player
Server-authoritative moves — the server independently validates every move (correct turn, empty cell, valid index) rather than trusting the client, so the game can't be manipulated from the browser console
Win/draw detection — the server determines the outcome and returns it to both players
Winning line highlight — the three winning cells are highlighted the moment a game ends
Safe restart flow — Restart is disabled until a game actually ends, so a mid-game reset can't wipe out an opponent's progress
Disconnect handling — if a player leaves mid-game, the other player is notified and the room is cleaned up
Responsive dark UI — clean, minimal interface that works on desktop and mobile
🛠️ Technologies Used
Node.js — server runtime
Express — serves the static frontend
Socket.IO — real-time, bidirectional communication between client and server
HTML / CSS / Vanilla JavaScript — frontend structure, styling, and game logic
🚀 Getting Started
Prerequisites
Node.js and npm installed
Installation
bash
git clone https://github.com/srimathaa/tic-tac-toe.git
cd tic-tac-toe
npm install
Run it
bash
node server.js

Open http://localhost:3000 in your browser.

⚠️ Note: localhost only works on the same machine. To play with a friend who isn't on your local network, the app needs to be deployed to a hosting service (see below) — a friend visiting localhost:3000 on their own computer will not connect to your game.

Playing locally with someone on the same wifi

Find your local network IP (e.g. 192.168.x.x) and have them visit http://<your-ip>:3000 instead of localhost.

Playing with someone remotely

Deploy the app (e.g. to Render or Railway) and share the public URL — anyone can then join from anywhere, no setup required on their end.

📂 Project Structure
tic-tac-toe/
├── server.js         # Express + Socket.IO server: matchmaking, game state, move validation
├── public/
│   └── index.html    # Frontend: board UI, styling, and client-side game logic
└── package.json
🕹️ How to Play
Open the app and click Find Match
Wait for an opponent to be matched (or open a second tab/browser to test solo)
Take turns clicking cells — the server enforces whose turn it is
When a game ends, the winning line highlights and Restart becomes available
Click Restart to play again in the same room
🔮 Future Improvements
 Reconnect grace period — resume a game after a brief disconnect instead of ending it immediately
 Score tracking across rematches within the same room
 Deploy to a public host for easy sharing with friends
 Spectator mode
 Optional AI opponent for solo play
👨‍💻 Developer

Built by Srimatha — GitHub

📜 License

Open-source and free to use for learning and personal projects.
