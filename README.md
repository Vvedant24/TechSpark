# CampusOne

CampusOne is a unified campus digital platform designed to reduce queues, save time, and improve coordination between students, vendors, and campus administration.

It brings multiple essential campus services into a single, intelligent system, making daily campus operations smoother, faster, and more transparent.

---

## 👥 Team Members

- Varad Chandurkar  
- Kashish Dharmik  
- Vedant  

---

## 📌 Problem Statement

In most campuses, students face long queues and fragmented systems for food ordering, document printing, and administrative services.  
Vendors and administrators also lack a centralized platform to manage requests efficiently, leading to delays and poor coordination.

---

## 💡 Solution Overview

CampusOne solves this by providing a **role-based unified digital platform** where:

- Students can access all campus services from one dashboard
- Vendors receive and manage tasks digitally
- Transparency is maintained through real-time status updates and activity tracking

---

## 🚀 Key Features

### 🔐 Authentication & Role Management
- Firebase-based authentication
- Single login page for all users
- Role-based dashboards (Student, Food Vendor, Print Vendor)

---

### 🎓 Student Dashboard
Students can:
- Pre-order food
- Request document printing
- Apply for administrative services (e.g., bonafide requests)
- Track order and request status in real time
- View complete activity history since signup
- See recent activities on the dashboard
- Post and view doubts and notes
- Log out securely

---

### 🍽️ Food Vendor Dashboard
Food vendors can:
- View food orders placed by students
- Mark orders as **Ready** after preparation
- Update order status in real time

---

### 🖨️ Print Vendor Dashboard
Print vendors can:
- View document print requests
- Mark printing tasks as **Completed**
- Update request status for students

---

### 📦 Pickup Confirmation System
- After vendor completion, students see a **Confirm Pickup** option
- Students can mark orders as **Picked Up**
- Ensures transparency between students and vendors

---

### 📚 Doubts & Notes Section
- Students can post doubts and share notes
- Teachers can ask and respond to questions
- Designed to support academic collaboration

---

## 🛠️ Tech Stack

- **Frontend:** HTML, CSS, JavaScript  
- **Backend / Database:** Firebase  
- **Authentication:** Firebase Authentication  

---

## ⚙️ Current Status

### ✅ Fully Functional
- Food ordering system
- Print request system
- Role-based dashboards
- Authentication and authorization

### 🚧 Partially Implemented
- Admin services (structure ready, can be expanded)
- Recent activity tab (currently hard-coded)

---

## 🔮 Future Enhancements

- OTP-based order pickup confirmation for vendors (improved transparency)
- Fully functional admin services module
- Integration of **Gemini API** in the doubts section to:
  - Filter irrelevant or inappropriate doubts
  - Allow only meaningful academic queries
- Dynamic real-time recent activity feed

---

📂 Project Structure
/project-root
│
├── login.html / login.js
├── dashboard.html / dashboard.js
├── profile.html / profile.js
│
├── food.html / food.js
├── print.html / print.js
│
├── non-students/
│   ├── food-vendor.html / food-vendor.js
│   ├── vendor-print.html / vendor-print.js
│
├── admin.html / admin.js
│
└── assets / css files
