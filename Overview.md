![Flood Guard](https://i.ibb.co.com/FwJ1ZPs/1.png)

# Flood Guard Backend



## Overview

**Flood Guard** is a web-based application designed to forecast floods in Bangladesh, providing crucial support to flood victims and rescuers. By leveraging location-based data, the platform aims to enhance disaster management and ensure timely assistance during flood emergencies.

### Mission

To predict floods and provide real-time navigation to safe shelters, ensuring the safety and well-being of flood victims while assisting rescuers in delivering necessary aid.

---

## Features

1. **Flood Forecasting**: 
   - Accurate predictions of flood occurrences based on real-time data.
   
2. **Shelter Navigation**: 
   - A mapping system guiding users to the nearest flood shelters.
   
3. **Rescuer Support**: 
   - Enables rescuers to find victims quickly and estimate the needed supplies (food, medicine).
   
4. **Mobile Tower Status**: 
   - Displays the operational status of nearby mobile towers to maintain communication.
   
5. **Emergency Alerts**: 
   - Sends alerts regarding emergencies and updates on flood conditions.

---

## Database Schema

The Flood Guard application utilizes a well-defined database schema to store essential data for flood management. The schema includes the following tables:

- **Emergency Alerts**
- **Mobile Towers**
- **Donations**
- **Water Levels**
- **Dead Bodies**
- **Victims**
- **Rescue Assignments**
- **Rescuers**
- **Weather Forecast**
- **Hospitals**
- **Floods**
- **Shelters**
- **Hydro Level Map**

### [View Database Schema](https://github.com/MisbahKhan0009/Flood-Guard-Server/blob/main/Flood%20Guard%20Schema.png)

---

## Technologies Used

- **Backend**: [Express.js](https://expressjs.com/)
- **Database**: [MySQL](https://www.mysql.com/)
- **Authentication**: [Firebase](https://firebase.google.com/)
- **File Management**: [Cloudinary](https://cloudinary.com/)

---

## API Documentation

The API provides various endpoints for interacting with the Flood Guard system, including data retrieval, submission, and real-time updates. 

### [Explore the API Documentation](https://machine-minds.postman.co/workspace/Machine-Minds-Workspace~68143e5b-1506-40b7-aafc-28800ed0b3da/collection/34865508-448d07b8-ed46-49b1-b76b-6c0b43e72e94?action=share&creator=34865508)

---

## Installation Instructions

To set up the Flood Guard project locally, follow these steps:

### Prerequisites

- Ensure you have the following installed:
  - Node.js (version 16 or above)
  - npm (Node package manager)

### Steps

1. Clone the repository:
   ```bash
   git clone https://github.com/MisbahKhan0009/Flood-Guard-Server.git
   ```

2. Navigate into the project directory:
   ```bash
   cd Flood-Guard-Server
   ```

3. Install the dependencies:
   ```bash
   npm install
   ```

4. Start the development server:
   ```bash
   npm start
   ```

---

## Contributors

The Flood Guard project is developed by **Machine Minds**:

- [Misbah Khan](https://github.com/MisbahKhan0009)
- [Sabbir Hossain](https://github.com/Sabbir-Hossain22)
- Aritra Islam Saswato

---