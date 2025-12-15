# 🚀 PrepDeck: The Intelligent Interview Companion

## 📖 Overview
Preparing for technical interviews can be overwhelming. **PrepDeck** is a full-stack, interactive interview preparation platform designed to help developers master their core concepts—from Data Structures & Algorithms to Behavioral Questions.

Unlike static study lists, PrepDeck offers an immersive environment where you can actively track your retention, simulate real interview pressure, and manage your preparation journey.

## ✨ Complete Feature List

### 🔐 Authentication & Security
* **Secure Signup/Login:** Users must create an account to access the library ("Locked Experience").
* **Smart Validation:** Client-side checks ensure passwords contain a mix of uppercase, lowercase, and numbers.
* **Duplicate Prevention:** Database-level unique indexing prevents multiple accounts with the same email.
* **Secure Session:** Logout functionality completely clears session data from the browser.

### 🧠 Flashcard Study Mode (Active Recall)
* **Interactive Interface:** Cards feature a flip animation to reveal answers.
* **Narrative-First Edit Mode:** Users can modify default answers to fit their personal stories and insights.
* **Shuffle Mode:** Randomizes card order to prevent rote memorization.
* **Self-Assessment:** Users mark cards as "Know" or "Still Learning" during the session.
* **Targeted Practice:** At the end of a session, users can choose to **"Practice Only Wrong Cards"** to focus on weak points.

### ⏱️ Practice Test Mode (Simulation)
* **Real-Time Pressure:** A built-in **3-minute timer** simulates actual interview constraints.
* **Instant Feedback:** Multiple-choice format with immediate scoring upon completion.
* **Result Analysis:** Detailed breakdown of performance after every test.

### 📊 The Command Center (Dashboard)
* **Visual Activity Chart:** A dynamic graph updates in real-time to show progress (Empty state vs. Active state).
* **Total Accuracy Score:** A running calculation of every correct answer vs. total questions attempted.
* **Hard Reset:** A "Reset" button that syncs with the database to wipe all progress and return the user to a clean slate.

### 📂 "My Decks" & Organization
* **Smart Progression (The 90% Rule):**
    * **Completed:** Decks with scores below 90%.
    * **Mastered:** Decks are only promoted here if the user scores **above 90%**.
* **Favorites System:** Star icon to pin frequently used decks to the top of the library.
* **To-Do List:** Integrated task manager for non-technical prep (e.g., "Research Company Culture").
* **Deck Management:** Users can remove decks from their list using the **Trash/Delete** icon.

## 🛠️ Tech Stack & Architecture

**Frontend:**
* **React.js:** For a responsive, app-like user interface.
* **Context API (AuthContext):** A centralized "hub" that manages global user state (sessions, login status) to avoid prop-drilling.
* **Axios:** Handles asynchronous HTTP requests to the backend.

**Backend:**
* **Node.js & Express.js:** RESTful API handling secure routes (GET, POST, PUT).
* **Bcrypt:** For secure password hashing.

**Database:**
* **MongoDB Atlas:** Cloud database utilizing unique indexing (to prevent duplicate emails) and nested schemas to handle user-specific progress (`completedDecks`, `masteredDecks`, `todos`).

## 🚀 Getting Started

### Prerequisites
* Node.js installed
* MongoDB Atlas connection string

### Installation

1.  **Clone the repository**
    ```bash
    git clone [https://github.com/yourusername/prepdeck.git](https://github.com/yourusername/prepdeck.git)
    cd prepdeck
    ```

2.  **Install Backend Dependencies**
    ```bash
    cd server
    npm install
    ```

3.  **Install Frontend Dependencies**
    ```bash
    cd ../client
    npm install
    ```

4.  **Environment Setup**
    Create a `.env` file in the `server` folder and add your MongoDB credentials:
    ```env
    MONGO_URI=your_mongodb_connection_string
  
    ```

5.  **Run the App**
    * Start Backend: `node server.js` (in server folder)
    * Start Frontend: `npm start` (in client folder)

## 👥 Contributors

* **Ruchi Barbhaya:** Full Stack Developer
* **Tanvi Misar:** Full Stack Developer

---
*Built with MERN Stack.*
