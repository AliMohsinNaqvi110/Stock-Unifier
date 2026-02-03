# 📦 Stock Unifier

**Mobile Inventory Management System**

<p align="center">
  <img src="screenshots/admin-dashboard.png" alt="Dashboard View" width="300">
</p>

Stock Unifier is a mobile-first inventory management system built to streamline inventory tracking and vendor coordination for distributors. The application focuses on solving real-world multi-vendor challenges using a scalable NoSQL architecture while maintaining offline support and strong performance.

---

## 🚩 Problem

Distributors often manage inventory across multiple vendors, each operating independently. Traditional inventory systems struggle to:

- Model distributor–vendor relationships cleanly
- Scale in NoSQL databases without complex queries
- Provide unified inventory insights
- Support offline usage in mobile environments

The challenge was to design a system that accurately reflects real-world business relationships while remaining scalable, performant, and easy to onboard.

---

## 💡 Solution

I designed a multi-vendor relationship model using Firebase Cloud Firestore that allows vendors to securely link themselves to a distributor during onboarding using a shared key.

This approach:

- Eliminates manual vendor linking
- Avoids expensive relational queries in NoSQL
- Keeps data access scoped and secure
- Scales naturally as vendors grow

The mobile app is built with Flutter and includes local data persistence to support offline workflows.

---

## 🧠 System Design & Architecture

### Distributor–Vendor Relationship

- Distributors generate a unique distributor key upon account creation
- Vendors must provide this key during signup
- Vendors are automatically linked to the correct distributor
- Firestore documents store references using this key to enable efficient querying

### Data Persistence

- Cloud Firestore for real-time, scalable cloud data
- SQLite for local caching and offline access
- Seamless sync between local and remote data sources

### State Management

- Provider is used to manage application state
- Ensures predictable data flow and UI updates across the app

---

## 🛠 Tech Stack

- **Frontend:** Flutter
- **State Management:** Provider
- **Backend:** Firebase
- **Database:**
  - Cloud Firestore (remote, real-time)
  - SQLite (local persistence)
- **Authentication:** Firebase Authentication

---

## 🚀 Key Features

- Multi-vendor inventory management
- Secure distributor–vendor onboarding via shared key
- Offline-first experience with local data persistence
- Real-time inventory synchronization
- Role-based access control for vendors
- Inventory insights and aggregated distributor-level views
- Scalable NoSQL data modeling

---

## 📊 Inventory Insights

Stock Unifier provides distributors with a consolidated view of inventory across all connected vendors, enabling:

- Better stock visibility
- Improved decision-making
- Reduced manual reconciliation

---

## 📷 Screenshots

Screenshots are included to demonstrate key flows and UI states of the application.

_(See the `/screenshots` directory for more visuals.)_

---

## 🔍 What I Learned

- Designing relational-style data models in NoSQL databases
- Balancing real-time cloud sync with offline-first mobile experiences
- Structuring scalable distributor–vendor relationships
- Applying clean state management patterns in Flutter

---

## 📎 Links

- **Designs (Figma):** https://www.figma.com/design/RAT0VhZ5s377BmFg7DUAph/Dashboard?node-id=0-1&p=f&t=b5Yvd74rsNzJ2TOv-0

---

## 📌 Future Improvements

- Advanced analytics and reporting dashboards
- Automated low-stock alerts
- Improved conflict resolution for offline sync
