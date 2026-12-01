# AttendPulse — Student Management & Attendance System

A browser-based Student Management and Smart Attendance System built with HTML5, CSS3, and vanilla JavaScript for **Brainware University** (Barasat, Kolkata).

## Features
- **Role-Based Login**: Separate portals for Teacher/Admin and Students with session persistence.
- **Student Records CRUD**: Add, view, search, filter, update, and delete student records (`studentId`, `fullName`, `email`, `phone`, `course`, `semester`, `address`) with inline validation and duplicate-ID checks.
- **Live Attendance Tracking**: Mark Present, Absent, or Late per course and date, with automatic KPI updates, 75% target calculator, and low-attendance alerts.
- **Leave Workflow**: Students can submit leave requests; teachers can approve or reject them with real-time sync.
- **Reports & Exports**: Export attendance summaries and student rosters to CSV/JSON.
- **Client-Side Persistence**: Uses browser `localStorage` (`studentRecords`) so data persists across page reloads.

## Demo Credentials
| Role | Username | Password |
| :--- | :--- | :--- |
| **Teacher / Admin** | `admin` (or `admin <Name>`) | `BrainwareAdminGear` |
| **Student** | `<Student Name> <Course><Year>` (e.g., `Siddharth Roy CS2026`) | `Brainware123` |

## Run Locally
1. Clone the repository:
   ```bash
   git clone [https://github.com/](https://github.com/)<your-username>/student-management-system.git
