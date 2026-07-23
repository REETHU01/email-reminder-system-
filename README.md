# Email Automation & Reminder System

A full-stack automation platform for scheduling and sending email reminders, with a Python/FastAPI backend and a Next.js analytics dashboard.

## Features

- Email reminder automation with due-date scheduling
- CSV-based contact and reminder management
- Dynamic, template-based email personalization
- FastAPI backend with REST endpoints
- Downloadable CSV reports of send results
- File-based logging
- Live analytics dashboard with charts
- Dry-run mode to simulate sends without a real SMTP server

## Tech Stack

**Backend**
- Python 3
- FastAPI + Uvicorn
- Pandas
- python-dotenv
- smtplib (SMTP email sending)
- `schedule` (job scheduling)

**Frontend**
- Next.js 16
- React 19 + TypeScript
- Tailwind CSS 4
- Recharts
- lucide-react

## Project Structure

```
Email-Automation-Reminder-System/
├── api.py                 # FastAPI app (dashboard + automation endpoints)
├── main.py                 # CLI entry point that processes due reminders
├── requirements.txt         # Python dependencies
├── data/
│   ├── contacts.csv         # Contact list
│   └── reminders.csv        # Scheduled reminders
├── templates/
│   └── reminder_template.txt
├── src/
│   ├── config.py             # Env/config loading
│   ├── csv_reader.py          # Reads contacts/reminders CSVs
│   ├── email_sender.py         # SMTP sending logic
│   ├── logger_setup.py          # Logging configuration
│   ├── report_generator.py       # Writes CSV reports to outputs/
│   ├── scheduler.py               # Due-date/time checks
│   └── template_engine.py          # Email template rendering
└── dashboard/                # Next.js frontend
    └── app/
```

## Prerequisites

- Python 3.10+
- Node.js 18+ and npm
- A Gmail (or other SMTP) account if you want to send real emails (optional — dry-run mode needs nothing)

## Setup

### 1. Clone the repository

```bash
git clone <repository-url>
cd Email-Automation-Reminder-System
```

### 2. Backend setup

Create and activate a virtual environment:

```bash
python3 -m venv venv

# Mac/Linux
source venv/bin/activate

# Windows
.\venv\Scripts\activate
```

Install Python dependencies:

```bash
pip install -r requirements.txt
```

Create a `.env` file in the project root with your email credentials:

```env
EMAIL_ADDRESS=your_email@gmail.com
EMAIL_PASSWORD=your_app_password
SMTP_SERVER=smtp.gmail.com
SMTP_PORT=587
DRY_RUN=True
```

- Leave `DRY_RUN=True` to simulate sends without contacting an SMTP server (no credentials required).
- Set `DRY_RUN=False` and provide real credentials to actually send emails. For Gmail, use an [App Password](https://support.google.com/accounts/answer/185833) rather than your account password.

### 3. Frontend setup

```bash
cd dashboard
npm install
```

## Running the Project

You need two terminals — one for the backend API, one for the frontend dashboard.

### Backend (FastAPI)

```bash
source venv/bin/activate   # if not already active
uvicorn api:app --reload
```

Runs at `http://localhost:8000`.

### Frontend (Next.js dashboard)

```bash
cd dashboard
npm run dev
```

Runs at `http://localhost:3000`.

### Running the reminder automation directly (CLI)

To process due reminders and generate a report without going through the dashboard:

```bash
python main.py
```

This reads `data/contacts.csv` and `data/reminders.csv`, sends (or simulates) emails for any reminder whose scheduled date/time has passed, and writes a report to `outputs/`. You can also trigger this from the dashboard, which calls the `/api/run-automation` endpoint.

## Data Files

- `data/contacts.csv` — columns: `name, email, company, role, event`
- `data/reminders.csv` — columns: `reminder_id, title, subject, scheduled_date, scheduled_time, template_name`

Both can be edited directly or managed through the dashboard's "Add Contact" and "Add Reminder" forms.

## Security Notes

Do not commit or upload:
- `.env`
- Real email passwords or app passwords
- Sensitive personal or company data in `data/`