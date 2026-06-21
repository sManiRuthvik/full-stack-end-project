# Course Scheduler Application

This is a full-stack web application designed for students and faculty to manage course schedules. 
- **Backend:** Java 17, Spring Boot 3.2.3, Spring Security (JWT), Spring Data MongoDB.
- **Frontend:** React.js, Vite, HTML/CSS.
- **Database:** MongoDB Atlas.

---

## 🛠 Prerequisites

To run this project on any machine, you must have the following installed:

1. **Java Development Kit (JDK) 17**
   - Download: [Eclipse Temurin JDK 17](https://adoptium.net/temurin/releases/?version=17)
   - Ensure the `JAVA_HOME` environment variable is correctly set and `java` is accessible from your terminal path.
   
2. **Node.js (LTS Version)**
   - Download: [Node.js Official Website](https://nodejs.org/)
   - This installation includes `npm`, which is required to run the frontend.

3. **MongoDB Atlas Account**
   - A free MongoDB Atlas cluster is required (or a local MongoDB instance).

---

## 🚀 Setting Up the Application

### 1. Database Configuration (Backend)
Before starting the backend, you must configure the database connection string.

1. Open `coursescheduler-backend/src/main/resources/application.properties`.
2. Locate the MongoDB configuration line:
   ```properties
   spring.data.mongodb.uri=mongodb+srv://<username>:<password>@<your-cluster-url>/coursescheduler?retryWrites=true&w=majority
   ```
3. Replace `<username>`, `<password>`, and `<your-cluster-url>` with your actual MongoDB Atlas database credentials.

### 2. Starting the Backend (Spring Boot)

The backend runs on **port 8080**. It includes a Maven Wrapper, so you do not need to install Maven globally.

**On Windows:**
```powershell
cd coursescheduler-backend
./mvnw.cmd spring-boot:run
```

**On Mac / Linux:**
```bash
cd coursescheduler-backend
./mvnw spring-boot:run
```
*Wait until you see the Spring Boot banner and a message saying `Started CourseschedulerBackendApplication`.*

### 3. Starting the Frontend (React / Vite)

The frontend runs on **port 5173**. You need to open a **new, separate terminal** for this step.

```bash
# Navigate to the frontend directory
cd coursescheduler/course-scheduler

# Install the necessary dependencies (only needed the first time)
npm install

# Start the development server
npm run dev
```

### 4. Accessing the Application
Once both servers are running:
1. Open your web browser.
2. Go to: `http://localhost:5173`
3. Click "Register" to create a new Student or Faculty account.
4. Log in with your new credentials and start using the system!

---

## 🧪 Application Features & Roles

### Faculty Role
- **Add Courses**: Creates a new course and validates that no other class is currently utilizing that specific time/day combination.
- **Dashboard**: View all available courses on the system, their credits, and locations.
- **Delete Courses**: Remove courses from the catalog.

### Student Role
- **Course Catalog**: View all courses offered by faculty.
- **Registration**: Enroll in courses. The system will prevent enrollment if you are already enrolled in a class at the exact same day/time (Time Clash Detection).
- **Weekly Timetable**: Visually plots your registered courses on a Monday-Friday schedule.
