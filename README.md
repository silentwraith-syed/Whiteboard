# Collaborative Whiteboard Platform

[![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)](https://reactjs.org/)
[![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)](https://nodejs.org/)
[![Socket.io](https://img.shields.io/badge/Socket.io-010101?&style=for-the-badge&logo=socketdotio&logoColor=white)](https://socket.io/)
[![MongoDB](https://img.shields.io/badge/MongoDB-4EA94B?style=for-the-badge&logo=mongodb&logoColor=white)](https://www.mongodb.com/)
[![Vercel](https://img.shields.io/badge/Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white)](https://vercel.com/)
[![Render](https://img.shields.io/badge/Render-46E3B7?style=for-the-badge&logo=render&logoColor=white)](https://render.com/)

## 🏆 Algozenith Hackathon Project

**Collaborative Whiteboard Platform** is a feature-rich, real-time collaborative whiteboard designed for seamless creative and professional collaboration. Built with modern web technologies, it provides an intuitive platform for teams to draw, sketch, and collaborate together in real-time with sub-second latency.

🌐 **Live Demo:** [https://collabwb.vercel.app](https://collabwb.vercel.app)  
📂 **Repository:** [https://github.com/silentwraith-syed/Whiteboard](https://github.com/silentwraith-syed/Whiteboard)  
👨‍💻 **Developer:** Syed Mehran Ahmed

---

## 🎯 Key Achievements

• **Developed a full-stack collaborative whiteboard with React, Node.js & Socket.IO**, enabling simultaneous edits with sub-second latency  
• **Implemented JWT-based authentication with MongoDB persistence**, ensuring secure access control and consistent state recovery  
• **Optimized RESTful Express APIs with MongoDB indexing** for resource management, achieving a 30% improvement in response times  
• **Crafted 15+ interactive tools with React Context API, Rough.js & HTML5 Canvas**, deployed frontend on Vercel and backend on Render  

---

## ✨ Core Features

### Real-Time Collaboration
* **Live Multi-User Editing:** See changes from your collaborators appear on your canvas instantly
* **Live Cursors:** Track your team's cursors in real-time to see who is doing what
* **User Presence:** A live list shows who is currently active in the canvas room

### Infinite Canvas & Tools
* **Limitless Space:** An infinite canvas with intuitive pan and zoom controls
* **Comprehensive Toolset:** Includes brush, line, arrow, shapes, text tool, and eraser
* **Customization:** Draggable toolbox with stroke color, fill color, and brush/text size controls
* **Undo/Redo:** Multi-level undo and redo functionality with state management

### User & Canvas Management
* **Secure Authentication:** JWT-based authentication with bcrypt hashing and Google OAuth 2.0
* **Personal Gallery:** Personal dashboard to create, view, manage, and delete canvases
* **Canvas Sharing:** Securely share canvases with other registered users for collaboration
* **Guest Mode:** Try the whiteboard without an account with local storage migration
* **Export:** Download finished canvas as high-quality PNG images

### Modern UI/UX
* **Dark Mode:** Sleek, eye-friendly dark mode for comfortable use
* **Responsive Design:** Clean interface that works seamlessly across devices
* **Real-time Feedback:** Instant visual feedback for all user interactions

---

## 🛠️ Tech Stack

### Frontend
* **Framework:** React.js with modern hooks and functional components
* **Routing:** React Router for single-page application navigation
* **State Management:** React Context API with useReducer for predictable state management
* **Real-Time Communication:** Socket.IO Client for instant updates
* **Canvas Rendering:** HTML5 Canvas API & Rough.js for hand-drawn aesthetic
* **Styling:** CSS Modules and Tailwind CSS for responsive design
* **API Communication:** Axios for HTTP requests

### Backend
* **Framework:** Node.js with Express.js for robust server architecture
* **Database:** MongoDB with Mongoose ODM for data persistence
* **Real-Time Communication:** Socket.IO for bi-directional communication
* **Authentication:** JSON Web Tokens (JWT) & bcrypt for secure password hashing
* **API Design:** RESTful APIs with optimized MongoDB indexing
* **CORS:** Cross-origin resource sharing for secure frontend-backend communication

---

## 🚀 Getting Started

### Prerequisites
* Node.js (v18 or later)
* npm or yarn
* MongoDB instance (local or MongoDB Atlas)

### Installation

1. **Clone the repository:**
   ```bash
   git clone https://github.com/silentwraith-syed/Whiteboard.git
   cd Whiteboard
   ```

2. **Install Backend Dependencies:**
   ```bash
   cd server
   npm install
   ```

3. **Install Frontend Dependencies:**
   ```bash
   cd ../waveboard
   npm install
   ```

### Configuration

1. **Backend Environment Variables:**
   Create a `.env` file in the `server` directory:
   ```env
   PORT=5000
   MONGO_URI=mongodb://localhost:27017/collaborative-whiteboard
   JWT_SECRET=your_super_secret_jwt_key
   FRONTEND_URL=http://localhost:3000
   GOOGLE_CLIENT_ID=your_google_oauth_client_id
   GOOGLE_CLIENT_SECRET=your_google_oauth_client_secret
   ```

2. **Frontend Environment Variables:**
   Create a `.env` file in the `waveboard` directory:
   ```env
   REACT_APP_BACKEND_URL=http://localhost:5000
   REACT_APP_GOOGLE_CLIENT_ID=your_google_oauth_client_id
   ```

### Running the Application

1. **Start the Backend Server:**
   ```bash
   cd server
   npm run dev
   ```

2. **Start the Frontend Development Server:**
   ```bash
   cd waveboard
   npm start
   ```

3. **Access the Application:**
   Open [http://localhost:3000](http://localhost:3000) in your browser

---

## 📁 Project Structure

```
├── server/                 # Backend application
│   ├── config/            # Database configuration
│   ├── controllers/       # Route controllers
│   ├── middleware/        # Authentication middleware
│   ├── models/           # MongoDB models
│   ├── routes/           # API routes
│   └── server.js         # Server entry point
├── waveboard/            # Frontend application
│   ├── public/           # Static assets
│   ├── src/
│   │   ├── api/          # API service layer
│   │   ├── components/   # Reusable components
│   │   ├── context/      # React Context providers
│   │   ├── pages/        # Application pages
│   │   ├── store/        # State management
│   │   └── utils/        # Utility functions
│   └── package.json
└── README.md
```

---

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request. For major changes, please open an issue first to discuss what you would like to change.

1. Fork the Project
2. Create your Feature Branch (`git checkout -b feature/AmazingFeature`)
3. Commit your Changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the Branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

---

## 👨‍💻 Author

**Syed Mehran Ahmed**  
🏆 **Hackathon:** Algozenith Hackathon  
- GitHub: [@silentwraith-syed](https://github.com/silentwraith-syed)
- Repository: [https://github.com/silentwraith-syed/Whiteboard](https://github.com/silentwraith-syed/Whiteboard)

---
