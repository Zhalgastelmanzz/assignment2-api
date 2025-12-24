# API Assignment – Random User Information App

## 📌 Project Overview

This project is a Node.js web application that demonstrates how to work with multiple external APIs to retrieve, process, and display data on the frontend.  
The application fetches a random user, gets information about their country, shows exchange rates for the local currency, and displays recent news related to that country.

The main goal of this project is to practice server-side API integration and clean project structure.

---

## 🛠 Technologies Used

- Node.js
- Express.js
- Axios
- Dotenv
- HTML, CSS, JavaScript

---

## 📂 Project Structure

api-assignment/
│
├── public/
│ └── index.html
│
├── server.js
├── .env
├── package.json
└── README.md


- `server.js` – core backend logic
- `public/index.html` – frontend UI
- `.env` – environment variables for API keys

---

## 🔗 APIs Used

1. **Random User API**  
   https://randomuser.me/api/  
   Used to generate random user data.

2. **REST Countries API**  
   https://restcountries.com/  
   Used to get country details based on the user's country.

3. **ExchangeRate API**  
   https://www.exchangerate-api.com/  
   Used to get exchange rates for the country’s currency.

4. **News API**  
   https://newsapi.org/  
   Used to fetch news headlines related to the user's country.

All API requests are handled on the server side.

---

## ⚙️ Setup Instructions

### 1️⃣ Install Node.js  
Make sure Node.js is installed on your system:
 node -v


### 2️⃣ Install dependencies
In the project folder run:


npm install


### 3️⃣ Create `.env` file
Create a `.env` file in the root directory and add:



EXCHANGERATE_API_KEY=your_exchange_rate_api_key
NEWS_API_KEY=your_news_api_key


### 4️⃣ Run the server


node server.js


The server will start at:


http://localhost:3000


---

## 🚀 How to Use

1. Open browser and go to:


http://localhost:3000

2. Click the **"Get Random User"** button.
3. View:
- User personal information
- Country details
- Exchange rates to USD and KZT
- Latest news headlines

---

## 🧠 Key Design Decisions

- All API logic is implemented in `server.js` to keep sensitive data secure.
- Environment variables are used for API keys.
- Frontend only displays processed data received from the backend.
- Clean and simple UI for better readability.
- Express static middleware is used to serve frontend files.

---

## ✅ Requirements Coverage

- Random User API integration ✔️
- REST Countries API integration ✔️
- Exchange Rate API integration ✔️
- News API integration ✔️
- Server-side logic only ✔️
- Port 3000 ✔️
- Clean project structure ✔️
- Responsive and user-friendly UI ✔️

---

## 👤 Author

Student: Telman Zhalgas 
Course: Web Technologies / API Assignment