
# MERN Internship Management System

A centralized platform for managing internship programs, connecting administrators, mentors, and interns while making everyday internship activities more organized, transparent, and efficient.

## 📌 About the Project

The **Internship Management System (IMS)** is a group project developed as part of our MERN Stack Internship.

The main goal of this project is to simplify how an organization manages its internship program. Instead of handling intern records, project assignments, daily attendance, weekly reports, and performance evaluations separately, the system brings everything together in one place.

Administrators can manage intern and mentor accounts, mentors can assign projects and tasks, and interns can track their work, submit progress reports, and view their feedback and evaluations.

## 🎯 Project Objectives

- Centralize intern and mentor information.
- Simplify project creation and task assignment.
- Track daily attendance and attendance percentages.
- Allow interns to submit weekly progress reports.
- Organize task submissions and mentor reviews.
- Evaluate intern performance using a structured marking system.
- Provide role-based access to relevant information and features.
- Improve communication, accountability, and transparency.

## 👥 User Roles

### 1. Admin
- Create and manage mentor and intern accounts.
- Assign interns to their respective mentors.
- View all interns, projects, tasks, attendance records, and evaluations.
- Monitor overall internship activities through the dashboard.

### 2. Mentor
- View and manage assigned interns.
- Create projects and assign interns to project teams.
- Create tasks with descriptions and deadlines.
- Review submitted tasks and approve them or request changes.
- Mark daily attendance.
- Review weekly reports and provide feedback.
- Evaluate interns based on their performance.

### 3. Intern
- View personal profile and assigned projects.
- Access assigned tasks and deadlines.
- Update task progress and submit completed work.
- Submit weekly progress reports.
- View personal attendance records.
- Check mentor feedback and evaluation results.

## ✨ Core Features

| Module | Description |
|---|---|
| Authentication & Authorization | Secure login with role-based access |
| Intern Management | Create, update, and manage intern profiles |
| Project Management | Create projects and assign interns |
| Task Management | Assign tasks, track progress, and review submissions |
| Attendance Management | Record and monitor daily attendance |
| Weekly Progress Reports | Submit and review weekly work reports |
| Performance Evaluation | Evaluate interns using a structured marking system |
| Dashboard | Display relevant information based on user roles |

## 🔄 How the System Works

1. The Admin creates mentor and intern accounts and assigns each intern to a mentor.
2. The Mentor creates a project and selects interns from their assigned team.
3. The Mentor creates tasks, sets deadlines, and assigns them to interns.
4. Interns work on their assigned tasks and submit a GitHub link or a short description of their work.
5. The Mentor reviews submissions and either approves them or requests changes with feedback.
6. Interns submit weekly progress reports, which are reviewed by their mentors.
7. Attendance is recorded regularly throughout the internship.
8. At the end of the internship, the Mentor evaluates each intern based on technical skills, project work, attendance and discipline, and communication.

## 🛠️ Technology Stack

This project is developed using the MERN Stack.

| Technology | Purpose |
|---|---|
| MongoDB | Database management |
| Express.js | Backend framework and REST API development |
| React.js | Frontend user interface |
| Node.js | Backend runtime environment |
| JavaScript | Application development |
| JWT | Authentication and authorization |

## 📁 Project Structure

```text
MERN_Internship_Mgmt_System/
│
├── client/                 # React frontend
│   ├── public/
│   └── src/
│       ├── assets/
│       ├── components/
│       ├── pages/
│       ├── layouts/
│       ├── services/
│       ├── context/
│       └── ...
│
├── server/                 # Node.js and Express backend
│   ├── config/
│   ├── controllers/
│   ├── middleware/
│   ├── models/
│   ├── routes/
│   ├── utils/
│   └── ...
│
├── .gitignore
└── README.md
```

*Note: This is a general structure and may change according to the actual implementation.*

## ⚙️ Getting Started

### Prerequisites

Make sure you have the following installed:

- Node.js
- npm
- MongoDB (local installation or MongoDB Atlas)
- Git

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR-USERNAME/MERN_Internship_Mgmt_System.git
```

### 2. Navigate to the Project Directory

```bash
cd MERN_Internship_Mgmt_System
```

### 3. Install Dependencies

Install backend dependencies:

```bash
cd server
npm install
```

Install frontend dependencies:

```bash
cd ../client
npm install
```

### 4. Configure Environment Variables

Create a `.env` file inside the `server` directory.

```env
PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_secret_key
```

**Important:** Never commit your actual credentials, database connection strings, or secret keys to GitHub.

### 5. Run the Application

Start the backend:

```bash
cd server
npm run dev
```

Start the frontend in another terminal:

```bash
cd client
npm run dev
```

*Note: These commands assume the corresponding scripts are configured in the package.json files.*

## 🔐 Security & Access Control

- Passwords are stored in hashed form.
- JWT-based authentication is used for login sessions.
- Access is controlled according to user roles.
- Admins have organization-wide read access to internship records.
- Mentors can manage only their assigned interns and their own projects and tasks.
- Interns can access and manage only their own information and assigned work.
- Important ownership and permission checks are enforced on the backend.

## 📅 Development Timeline

The project is planned as a four-week group development project.

| Week | Planned Activities |
|---|---|
| Week 1 | Planning, database design, project setup, authentication, and intern management |
| Week 2 | Project management, task management, and attendance |
| Week 3 | Weekly reports, evaluations, dashboards, and validation |
| Week 4 | Testing, bug fixing, deployment, documentation, and presentation |

## 🚀 Future Enhancements

The following features may be considered for future development:

- Notifications for task assignments and submissions.
- File uploads for task submissions and reports.
- Automated internship certificate generation.
- Notice board and announcements.
- Export attendance and evaluation records.
- Internship batches and intake management.

## 🤝 Team Collaboration

This is a collaborative group project involving: Saroj Dhital, Gaurab Magar and Isha Karki as a team of three interns as part of our MERN Stack Internship.

We follow a collaborative development approach using Git and GitHub to manage source code, track changes, and coordinate contributions among team members.

All team members contribute to building, testing, and improving the application.

## 📌 Project Status

**Currently under development.**

Features, documentation, and implementation details will be updated as the project progresses.

## 📄 License

This project is developed for educational and internship purposes. Licensing details can be added as the project evolves.

---
