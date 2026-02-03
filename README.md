# 🏃‍♂️ Fitness Tracker AI

A full‑stack **AI‑powered calorie tracking web application** that helps users monitor their daily food intake and calories burned through physical activities. The platform provides personalized recommendations based on user profile data (height, weight, BMI), visual analytics, health reports, and an AI feature powered by **Google Gemini API** to estimate calories for foods when nutritional information is unknown.

---

## 🌟 Key Highlights

* 🔐 Secure user authentication
* 🍽️ Food intake tracking (manual + AI assisted)
* 🏃 Activity & calorie burn tracking
* 📊 Interactive charts and reports
* 🎯 Personalized calorie recommendations (safe zones)
* 🤖 AI food recognition using Google Gemini API
* 🌙 Light / Dark mode support

---

## 🚀 Features

### 👤 User Profile & Personalization

* Users create profiles using **height, weight, age, and BMI**
* Calculates recommended daily calorie intake and burn targets
* Tracks progress against personalized safe zones

### 🍔 Food Intake Tracking

* Log meals for breakfast, lunch, dinner, and snacks
* Manual calorie entry support
* AI-based calorie estimation for unknown foods

### 🏋️ Activity Tracking

* Log physical activities performed during the day
* Enter calories burned per activity
* Total daily calorie burn calculation

### 📈 Analytics & Reports

* Visual graphs for:

  * Calories consumed vs calories burned
  * Daily and weekly progress
* Health reports highlighting safe and unsafe zones

### 🤖 AI Food Detection (Google Gemini API)

* Identifies food items from user input
* Estimates approximate calorie values
* Helps users log food without knowing nutritional details

### 🎨 UI & UX

* Clean and responsive UI
* Light/Dark theme toggle
* Toast notifications for user feedback

---

## 🧪 Tech Stack

### Frontend

* **React + Vite**
* React Router
* Tailwind CSS
* Lucide React Icons
* React Hot Toast

### Backend

* **Strapi** (Headless CMS)
* Axios
* REST APIs
* JWT Authentication

### AI Integration

* **Google Gemini API** (Food recognition & calorie estimation)

---

## 📸 Screenshots

### 🔐 Login Page

<img width="1231" height="713" alt="image" src="https://github.com/user-attachments/assets/05743b84-ff58-45f9-8fe4-9babdde4526c" />


### 🏠 Dashboard

<img width="1895" height="821" alt="image" src="https://github.com/user-attachments/assets/f33b2953-b29a-4981-8e3b-37988fae4c5a" />

### 🍽️ Food Log

<img width="1898" height="815" alt="image" src="https://github.com/user-attachments/assets/052f03d3-062e-45ce-b0b5-cd6909135f74" />


### 🏃 Activity Log

<img width="1885" height="829" alt="image" src="https://github.com/user-attachments/assets/98384dc3-c56b-4a5f-a5b0-4ce28334fb63" />


### 📊 Analytics & Reports

<img width="1172" height="831" alt="image" src="https://github.com/user-attachments/assets/c54879b3-5b50-46e7-a63b-83a307d7e6bb" />


## ⚙️ Installation & Setup

### 1️⃣ Clone the Repository

```bash
git clone https://github.com/vaziq-ahmed/Fitness-Tracker-AI.git
```

### 2️⃣ Frontend Setup

```bash
cd client
npm install
npm run dev
```

### 3️⃣ Backend Setup (Strapi)

```bash
cd server
npm install
npm run develop
```

### 4️⃣ Environment Variables

Create a `.env` file and add:

```env
VITE_GEMINI_API_KEY=your_google_gemini_api_key
```

---

## 🧠 How the AI Feature Works

1. User enters food details they are unsure about
2. Request is sent to Google Gemini API
3. AI identifies the food item
4. Estimated calorie value is returned
5. Data is logged into the food tracker

---

## 🔮 Future Enhancements

* 📷 Image-based food recognition
* 📱 Mobile app version (React Native)
* 📦 Barcode scanner for packaged foods
* 🤝 Social & community features
* ☁️ Cloud image storage

---

## 👨‍💻 Author

**Vaziq Ahmed**
vaziqahmed453@gmail.com

---

