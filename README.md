# 🍿 WatchParty

**WatchParty** is a distributed web platform designed to bring people together by synchronizing video playback with a real-time social experience. Whether you are hosting a movie night or watching a stream with friends, WatchParty ensures everyone sees the same frame at the same time while discussing it in a live chat.

## 📂 Project Ecosystem & Repositories

The project is built using a microservices architecture to handle streaming, chat, and the main application logic separately. Below are the links to all the components that make up the WatchParty ecosystem:

| Component | Repository URL | Description |
| :--- | :--- | :--- |
| **WatchParty Room Frontend** | [**View Repository**](https://github.com/Arlan-Z/watchparty-room) | The core React/Vite interface where users watch and chat. |
| **Streaming Service** | [**View Repository**](https://github.com/Arlan-Z/watchparty-nodejs-streaming-service) | Node.js service handling video data streams. |
| **Chat Service** | [**View Repository**](https://github.com/Arlan-Z/watchparty-nodejs-chat-service) | Socket.IO backend for real-time messaging. |
| **Main Platform Frontend** | [**View Repository**](https://github.com/Karimkhanov/WatchParty_Front) | The main dashboard and lobby interface. |
| **Main Platform Backend** | [**View Repository**](https://github.com/Karimkhanov/WatchParty_Back) | Core backend logic and API handling. |

---

## 🚀 Key Features (Room Frontend)

The **WatchParty Room Frontend** is a Vite-powered React application designed for performance and real-time interaction. It serves as the actual "room" where the viewing happens.

### 🔗 Room-Aware Routing
*   Utilizes **React Router** to dynamically resolve unique room identifiers via the `/room/:roomId` route.
*   Includes graceful error handling and placeholder screens for invalid or missing room IDs, ensuring a smooth user journey.

### 🎥 Embedded Video Playback
*   Features a custom **Video Component** that renders hosted MP4 streams.
*   Ensures a synchronized viewing experience where all participants in a specific room watch the same video feed simultaneously.

### 💬 Real-Time Group Chat
*   **Socket.IO Integration:** Connects directly to the Chat Service to broadcast and receive messages instantly.
*   **History Persistence:** Fetches chat history via REST API upon joining, so new users have context.
*   **Live Updates:** New messages stream into the timeline automatically without refreshing the page.

### 👤 Persistent User Identity
*   Generates a unique **UUID** for every participant.
*   Stores identity in the browser's `localStorage`, ensuring that a user maintains their sender identity (name/avatar) even if they refresh the page or rejoin the room.
---