# GRIDWATCH GH
### Community Electricity Outage Monitoring and Safety Management System

## 1. Project Name

**GridWatch GH – Community Electricity Outage Monitoring and Safety Management System**

## 2. Project Overview

GridWatch GH is a web-based platform developed to help individuals and communities monitor, report and share information about electricity outages.

The application allows registered users to report power interruptions in their communities, view reports submitted by other users and vote on existing reports to help confirm outage information.

The platform also provides electricity safety tips and safety advisories to educate users on precautions to take during power interruptions. Users can save useful safety tips for future reference.

The main objective of GridWatch GH is to improve community awareness, information sharing and preparedness during electricity outages.

## 3. Deployment Links

### Frontend
- **Render:** https://gridwatch-gh-frontend.onrender.com
- **GitHub Repository:** https://github.com/sackeyniiayebi-svg/gridwatch_gh.git

### Backend
- **Render:** https://gridwatch-gh-backend.onrender.com
- **GitHub Repository:** https://github.com/sackeyniiayebi-svg/gridwatch_gh.git



## 4. Login Details

Authentication is required to access certain application features.

Use the test account created during application testing.

- **Username/Email:** [Enter your registered test email]
- **Password:** [Enter your test account password]

Users can also create a new account through the registration page.

## 5. Feature Checklist

The following features have been implemented and tested:

| No. | Feature | Description | Status |
|---|---|---|---|
| 1 | User Registration | Allows new users to create accounts. |  Completed |
| 2 | User Login | Allows registered users to access the platform. | Completed |
| 3 | User Logout | Allows authenticated users to end their sessions. |  Completed |
| 4 | Outage Reporting | Allows users to submit electricity outage reports. |  Completed |
| 5 | Outage Display | Displays submitted outage reports on the dashboard. |  Completed |
| 6 | Outage Voting | Allows users to vote on reported outages. |  Completed |
| 7 | Safety Tips | Displays electricity-related safety information. |  Completed |
| 8 | Save Safety Tips | Allows users to save useful safety tips. |  Completed |
| 9 | Safety Advisories | Provides safety-related announcements and advisories. |  Completed |
| 10 | Database Integration | Stores and retrieves application information using PostgreSQL. |  Verified |

## 6. Technologies Used

### Frontend
- HTML5
- CSS3
- JavaScript

### Backend
- Node.js
- Express.js
- JavaScript

### Database
- PostgreSQL

### Development and Deployment Tools
- GitHub
- Render
- pgAdmin 4

## 7. Installation Instructions

Follow these instructions to run GridWatch GH locally.

### A. Backend Installation

**Requirements:**
- Node.js and npm
- PostgreSQL
- Git

**Steps:**

1. Clone the backend repository:

```bash
git clone https://github.com/sackeyniiayebi-svg/gridwatch_gh.git
```

2. Navigate into the backend folder:

```bash
cd gridwatch-gh-backend
```

3. Install the project dependencies:

```bash
npm install
```

4. Create a `.env` file in the backend root directory.

5. Add the required environment variables:

```env
DATABASE_URL=your_postgresql_connection_string
JWT_SECRET=your_secret_key
NODE_ENV=development
```

6. Create a PostgreSQL database and execute the SQL commands in:

```text
database/schema.sql
```

7. Start the backend server:

```bash
npm start
```

The backend server should now be running locally.

### B. Frontend Installation

1. Clone the frontend repository:

```bash
git clone https://github.com/sackeyniiayebi-svg/gridwatch_gh.git
```

2. Navigate into the frontend folder:

```bash
cd gridwatch-gh-frontend
```

3. Open the project folder in Visual Studio Code or another code editor.

4. Open `index.html` in a web browser, or use the Live Server extension in Visual Studio Code.

**Important:** For local frontend testing, ensure that the frontend API configuration points to your locally running backend server rather than the deployed Render backend.

### C. Database Configuration

GridWatch GH uses PostgreSQL to store application information, including:

- User accounts.
- Outage reports.
- Report votes.
- Safety tips.
- Saved safety tips.
- Safety advisories.

Ensure that the database connection details in the backend `.env` file are correct before starting the application.

## 8. Project Purpose

GridWatch GH aims to provide a convenient platform for community-based electricity outage reporting and information sharing.

By combining outage monitoring with safety education, the application helps users stay informed and better prepared during electricity interruptions.

## 9. Developer Information

**Project Name:** GridWatch GH

**Project Category:** Full-Stack Web Application

**Frontend Hosting:** Render

**Backend Hosting:** Render

## 10. Challenges Encountered and Solutions ##

During the deployment of GridWatch GH on Render, I encountered a database connectivity issue where the backend was unable to connect to PostgreSQL or properly initialize the database. This affected communication between the frontend and backend, preventing some application features from functioning correctly.

**Database:** PostgreSQL
# AI Accountability & Attribution Log
## Project: GridWatch GH – Community Power Outage Log & Backup Planner

### 1. AI Tools Used

| AI Tool | Tasks Supported | My Modifications and Verification |
|---|---|---|
| ChatGPT (OpenAI) | Provided guidance on HTML, CSS and JavaScript development, frontend-backend integration and application structure. | Reviewed the suggested changes, implemented them in the project and tested the website in a browser. |
| ChatGPT (OpenAI) | Assisted with PostgreSQL database configuration and troubleshooting database connectivity. | Configured the database connection, executed the database setup and verified that the application could communicate with the database. |
| ChatGPT (OpenAI) | Provided guidance on Node.js, Express.js, API configuration and backend deployment. | Managed the backend repository, configured environment variables and deployed the backend using Render. |
| ChatGPT (OpenAI) | Helped identify and troubleshoot JavaScript errors affecting website functionality. | Examined browser console errors, modified the JavaScript code and retested the application to confirm that the buttons and forms worked. |
| ChatGPT (OpenAI) | Provided guidance on GitHub repository management, deployment and project documentation. | Created the separate frontend and backend repositories, uploaded project files and prepared the README documentation. |

### 2. Personal Contributions and Verification

I actively participated in the development, configuration and deployment of GridWatch GH.

My contributions included:

- Creating and managing the frontend and backend GitHub repositories.
- Setting up and configuring the PostgreSQL database.
- Uploading and organizing the project files.
- Configuring and deploying the application using Render.
- Identifying errors through browser developer tools.
- Implementing suggested code corrections.
- Testing user registration and login.
- Testing outage reporting and voting.
- Verifying that safety tips, saved tips and safety advisories worked correctly.
- Testing the logout functionality.

### 3. Personal Reflection

One important problem I resolved during development involved JavaScript errors that prevented the website buttons from responding. Using the browser developer console, I identified an illegal return statement in the `app.js` file and corrected the duplicated code. I also resolved a missing `headers` function error, after which I retested registration, login and the other application features to confirm that they worked.

This experience improved my understanding of debugging, JavaScript functions and the importance of testing an application after making code changes.

### 4. Conclusion

ChatGPT was used as a development assistant for technical guidance, debugging, deployment support and documentation. However, I remained actively involved in implementing the changes, managing the project infrastructure and verifying the functionality of the deployed application.

**Project Name:** GridWatch GH  
**AI Tool:** ChatGPT (OpenAI)  
**Purpose:** Development assistance, debugging, deployment and documentation.
