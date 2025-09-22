# 🌐 DataWave – P2P File Sharing & Chat

**DataWave** is a browser-based peer-to-peer (P2P) file sharing and chat application built using **PeerJS**, **WebRTC**, and **WebSockets**.
It enables users to directly exchange files and chat in real-time without depending on centralized servers or cloud storage.

---

## ✨ Features

* 🔑 **Unique Peer IDs** – Automatically generated with option to change manually.
* 🌍 **Peer Discovery** – WebSocket server tracks connected peers.
* 📂 **File Sharing**

  * Supports large files via chunked transfer.
  * Real-time **progress bar & transfer speed**.
  * Accept or reject file requests.
* 💬 **Real-Time Chat** – Send instant messages to connected peers.
* 🎨 **Visual Effects** – Particle.js background and stats.js performance monitor.
* 💻 **Cross-Platform** – Works directly in browser, no installation required.

---

## 🛠️ Tech Stack

* **Frontend:** HTML, CSS, JavaScript
* **Libraries:** PeerJS, particles.js, stats.js, FileSaver.js
* **Backend:** Node.js with WebSocket (`ws`)
* **Protocols:** WebRTC (peer-to-peer) + WebSockets (signaling)

---

## 📂 Project Structure

```
DataWave/
│── index.html        # UI and layout
│── styles.css        # Styling
│── script.js         # P2P logic (files + chat)
│── particles.js      # Particle animation
│── server.js         # WebSocket signaling server
│── package-lock.json # Dependency lock file
```

---

## ⚡ Getting Started

### 1️⃣ Clone the repository

```
git clone https://github.com/AchyutPatel/DataWave.git
cd DataWave
```

### 2️⃣ Install dependencies

```
npm install
```

### 3️⃣ Run the WebSocket server

```
node server.js
```

Server runs on `ws://localhost:8080` by default.

### 4️⃣ Open the app

* Open `index.html` in your browser.
* Your **Peer ID** will be generated automatically.

---

## 📌 Usage

1. Copy your Peer ID and share with another peer.
2. Select a peer from the connected list.
3. Send a file or chat message.
4. Receiver can accept/reject the file request.
5. Progress bar + speed indicator show real-time transfer updates.

---

## 📸 Screenshots

> Add your screenshots here (UI, file transfer, chat window).
> Example:

```
![Homepage](screenshots/home.png)
![File Transfer](screenshots/transfer.png)
```

---

## 🏷️ Tags

```
p2p, peer-to-peer, file-sharing, chat-app, webrtc, peerjs, websocket, javascript, nodejs, realtime, files, open-source, datawave
```

---

## 🤝 Contributing

Pull requests are welcome. For major changes, please open an issue first to discuss your ideas.

---

## ⭐ Support

If you find this project useful, don’t forget to **star ⭐ the repo** and share with others!

---
