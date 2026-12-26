# School Management System

A web-based School Management System developed to simplify and manage daily school operations through a centralized platform.

The system provides separate modules for managing students, teachers, staff, parents, classes, attendance, examinations, fees, and other academic activities.

## Technologies Used

### Frontend
- Vue.js 3
- Vite
- Vue Router
- Pinia
- Axios
- Tailwind CSS 4

### Backend
- PHP 8.3+
- Laravel 13
- Laravel Sanctum
- Spatie Laravel Permission

### Database
- MySQL

## Main Features and Modules

- **Student Management:** Manage student records and information.
- **Teacher Management:** Manage teacher profiles and details.
- **Staff Management:** Maintain staff information.
- **Parent Management:** Manage parent records.
- **Class Management:** Organize classes and sections.
- **Subject Management:** Manage academic subjects.
- **Academic Sessions:** Manage academic sessions.
- **Enrollment Management:** Handle student enrollments.
- **Attendance Management:** Maintain student attendance records.
- **Timetable Management:** Manage class timetables.
- **Examination Management:** Organize examinations.
- **Results Management:** Manage examination results.
- **Fee Management:** Manage fee types, fee structures, invoices, and payments.
- **Authentication:** Login, logout, and account password management.
- **Notifications:** Support for notification-related functionality.

## Project Structure

```text
School-Management-System-Laravel/
│
├── backend/
│   ├── app/
│   ├── bootstrap/
│   ├── config/
│   ├── database/
│   ├── public/
│   ├── resources/
│   ├── routes/
│   ├── tests/
│   ├── .env.example
│   └── composer.json
│
├── frontend/
│   ├── public/
│   ├── src/
│   ├── .env.example
│   └── package.json
│
├── .gitignore
└── README.md
```

## Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/ToufeeqQader/School-Management-System-Laravel.git
```

Navigate into the project:

```bash
cd School-Management-System-Laravel
```

### 2. Backend Setup (Laravel)

Navigate to the backend directory:

```bash
cd backend
```

Install PHP dependencies:

```bash
composer install
```

Create your environment file:

```bash
cp .env.example .env
```

Generate the application key:

```bash
php artisan key:generate
```

Configure your database credentials in the `.env` file.

Run database migrations:

```bash
php artisan migrate
```

Start the Laravel development server:

```bash
php artisan serve
```

Backend will run at:

```text
http://127.0.0.1:8000
```

### 3. Frontend Setup (Vue.js)

Open another terminal and navigate to the frontend directory:

```bash
cd frontend
```

Install frontend dependencies:

```bash
npm install
```

Create the frontend environment file using `.env.example` and configure the API URL:

```env
VITE_API_BASE_URL=http://127.0.0.1:8000/api
```

Start the frontend development server:

```bash
npm run dev
```

Vite will display the local development URL in the terminal.

### 4. Production Build

To create an optimized frontend build:

```bash
npm run build
```

## API Structure

The Laravel backend provides API routes for:

- Authentication
- Students
- Teachers
- Staff
- Parents
- Classes and Sections
- Subjects
- Academic Sessions
- Enrollments
- Attendance
- Timetables
- Examinations
- Examination Results
- Fee Types and Structures
- Fee Invoices and Payments

## Security

- Environment files containing private credentials are excluded from the repository.
- Use `.env.example` to configure your local environment.
- Do not upload passwords, API keys, database credentials, or other sensitive information.
- Authentication and permission-related functionality is handled through Laravel packages.

## Future Improvements

- Improve dashboard analytics and reporting.
- Expand notification functionality.
- Enhance user roles and permission management.
- Improve the user interface and user experience.
- Add additional reporting and academic management features.

## Developer

**Toufeeq Qader**

- GitHub: [ToufeeqQader](https://github.com/ToufeeqQader)
- Project Repository: [School-Management-System-Laravel](https://github.com/ToufeeqQader/School-Management-System-Laravel)

## License

This project is currently provided for educational and development purposes. No specific open-source license has been declared.
