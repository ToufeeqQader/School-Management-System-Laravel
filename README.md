School Management System (Laravel + Vue 3)
A web-based School Management System built with a Laravel REST API backend and a Vue 3 frontend. The application is organized into separate backend and frontend projects.
Technology Stack
- Backend: PHP 8.3+, Laravel 13, Laravel Sanctum, Spatie Laravel Permission
- Frontend: Vue 3, Vite, Vue Router, Pinia, Axios, Tailwind CSS 4
- Database: MySQL (or another database supported by Laravel)
- API: REST endpoints protected with Sanctum authentication and permission middleware
Main Modules
The API contains functionality for managing students, teachers, staff, parents, classes, sections, subjects, academic sessions, enrollments, attendance, timetables, exams, exam results, fee types, fee structures, invoices, and fee payments. It also includes login, logout, account password updates, and password-reset endpoints.
Repository Structure
School-Management-System-Laravel/
├── backend/       # Laravel API, migrations, models, controllers, routes, tests
└── frontend/      # Vue 3 application
Requirements
Install the following before running the project:
- PHP 8.3 or later and Composer
- Node.js 22.18+ (or 24.12+) and npm
- MySQL Server (if using MySQL)
1. Run the Backend
Open a terminal in the backend directory:
cd backend
composer install
Create your local environment file:
cp .env.example .env
On Windows PowerShell, use Copy-Item .env.example .env instead.

Update the database settings in backend/.env for your local MySQL database. For example:
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=school_management
DB_USERNAME=root
DB_PASSWORD=your_local_password
Create the database named school_management in MySQL, then run:
php artisan key:generate
php artisan migrate
php artisan serve
The Laravel API will be available at http://127.0.0.1:8000. API routes are defined in backend/routes/api.php and are normally prefixed with /api.
2. Run the Frontend
Open another terminal in the frontend directory:
cd frontend
npm install
Create a local frontend environment file by copying .env.example to .env.development (or create .env.development manually):
VITE_API_BASE_URL=http://127.0.0.1:8000/api
Start the Vue development server:
npm run dev
Vite will print the local frontend URL in the terminal. Open that URL in your browser.
3. Production Build
From the frontend directory:
npm run build
The generated production files are placed in frontend/dist/. Configure VITE_API_BASE_URL for the API address used by your deployment before building.
Tests
From the backend directory, run the Laravel test suite with:
php artisan test
Security Notes
- Never commit .env files, API keys, passwords, database dumps, or other private credentials.
- The repository includes .env.example templates only. Create your own local .env files.
- vendor/ and node_modules/ are intentionally excluded; install dependencies with Composer and npm.
- Review application configuration and change all default credentials before deploying publicly.
