

# Real-Time Chat Application 💬

A simple real-time chat web application built with **Spring Boot**, **WebSockets (SockJS + STOMP)**, and **Bootstrap** for the frontend UI.  
It allows multiple clients on different devices to connect to the same server and exchange messages instantly.

---

##  Features
- Real-time messaging using **WebSockets**  
- Built with **Spring Boot + STOMP** backend  
- Responsive frontend with **Bootstrap 5**  
- Works across multiple devices on the same network or internet  
- Messages automatically scroll and display sender name  

---

## Tech Stack
**Backend**
- Spring Boot  
- Spring WebSocket (SockJS, STOMP)  

**Frontend**
- HTML5, CSS, JavaScript  
- Bootstrap 5  
- SockJS client, STOMP.js  

## Getting Started

### Prerequisites
- Java 17+  
- Maven or Gradle  
- Browser (Chrome, Edge, Firefox)

## Tools Used
**Backend**
- Spring Boot
- Spring WebSocket (SockJS, STOMP)

**Frontend**
- HTML5, CSS, JavaScript
- Bootstrap 5
- SockJS client, STOMP.js

**Other Tools**
- ngrok (for sharing the app over the internet)
- Maven/Gradle (for building and running the project)

---

## How to Run It Locally

### Steps
1. Clone the repo:
   ```bash
   git clone https://github.com/your-username/realtime-chat.git
   cd realtime-chat
   ```

2. Build and run the Spring Boot app:
   - With Maven:
     ```bash
     ./mvnw spring-boot:run
     ```
   - Or with Gradle:
     ```bash
     ./gradlew bootRun
     ```

3. Open the app in your browser:
   ```
   http://localhost:8080/chat
   ```

---

## 🌐 How to Share with ngrok
To allow others to join your chat from outside your local network:

1. Install [ngrok](https://ngrok.com/download).
   ```bash
   brew install ngrok/ngrok/ngrok   # macOS (Homebrew)
   ```

2. Authenticate ngrok with your account:
   ```bash
   ngrok config add-authtoken <your-ngrok-token>
   ```

3. Start ngrok on port 8080:
   ```bash
   ngrok http 8080
   ```

4. Copy the HTTPS forwarding link provided by ngrok, e.g.:
   ```
   https://abcd-1234.ngrok-free.app
   ```

5. Share the chat page by appending `/chat`:
   ```
   https://abcd-1234.ngrok-free.app/chat
   ```

Now multiple users can chat in real time over the internet
