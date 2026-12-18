# IT 120 — Django SMS Gateway Application

A web-based SMS sending application built with **Python**, **Django**, **Bootstrap 5**, and the **UniSMS REST API** (`unismsapi.com`) for **IT 120 – Integrative Programming and Technologies**.

---

## 1. Application Objectives & Workflow

- **Purpose:** Provide a clean, secure web interface that enables users to compose and submit SMS messages through an external SMS gateway (UniSMS), validate inputs on both client and server sides, handle provider/network errors gracefully, and track sending attempts in a database.
- **Target Users:** Students, developers, or administrators testing and demonstrating API-driven SMS notifications.
- **SMS Sending Workflow:**
  1. User opens the web application (`/`).
  2. User enters a recipient phone number in international **E.164** format (e.g., `+639171234567`) and composes a message while watching the live character/segment counter and phone preview.
  3. On submission, Django validates the CSRF token, phone number format, and non-empty message.
  4. The service layer (`sms_app/services.py`) loads UniSMS credentials from `.env` and submits the message via `POST https://unismsapi.com/api/sms` using HTTP Basic Authentication.
  5. Every attempt is saved to `SMSLog` in SQLite, and the UI displays clear feedback distinguishing **provider submission/queuing** (`reference_id` & `queued` status) from **confirmed carrier delivery**.

---

## 2. Main Features

### Core Functional & Security Features
- **CSRF-Protected SMS Composition Form:** Recipient phone number input, message textarea, and Send SMS button protected by Django's `{% csrf_token %}`.
- **Client & Server-Side Input Validation:** Enforces non-empty inputs and strict E.164 phone format (`^\+[1-9]\d{7,14}$`).
- **Safe UniSMS Error Handling:** Catches missing Secret Keys, invalid credentials (`401`), IP allowlist/permission denials (`403`), insufficient credits (`402`), sender ID/bad request rejections (`400`/`422`), rate limits (`429`), server errors (`5xx`), and `requests.exceptions.RequestException` without exposing stack traces or API secrets.
- **Submission vs. Delivery Accuracy:** Success messages report the UniSMS Reference ID and provider status (`queued`) and explicitly note that carrier delivery is not yet confirmed.
- **Secure Credential Management:** Loads `SECRET_KEY`, `DEBUG`, `UNISMS_API_KEY`, `UNISMS_SENDER_ID`, and `UNISMS_API_URL` from `.env` via `python-dotenv`. `.env` is excluded from Git via `.gitignore`.

### Additional Features
- **SMS Message History Dashboard:** Logs every send attempt (`recipient`, `message`, `status`, `provider_sid`, `error_message`, `created_at`) in SQLite and displays summary stats plus the latest 20 attempts with status badges.
- **Live Character/Segment Counter & Message Preview:** Vanilla JavaScript updates character count (`0 / 1600`), SMS segment count (160-character standard), progress bar, and a live smartphone-style message preview bubble as the user types.

---

## 3. Technologies & Dependencies

- **Backend:** Python 3.11+, Django 5.2
- **SMS Gateway:** UniSMS REST API (`https://unismsapi.com/api/sms`) via `requests` (HTTP Basic Auth)
- **Environment Config:** `python-dotenv`
- **Frontend:** HTML5, CSS3, Bootstrap 5.3 (CDN), Bootstrap Icons (CDN), Vanilla JavaScript
- **Database:** SQLite (`db.sqlite3`, local development)

---

## 4. Installation & Setup Instructions

### 1. Clone the Repository
```bash
git clone <your-github-repo-url>
cd <repo-folder>
```

### 2. Create & Activate Virtual Environment

**Windows (PowerShell):**
```powershell
python -m venv venv
.\venv\Scripts\Activate.ps1
```

**macOS / Linux:**
```bash
python3 -m venv venv
source venv/bin/activate
```

### 3. Install Dependencies
```bash
pip install -r requirements.txt
```

### 4. Configure Environment Variables (`.env`)
Copy `.env.example` to `.env`:

**Windows (PowerShell):**
```powershell
Copy-Item .env.example .env
```

**macOS / Linux:**
```bash
cp .env.example .env
```

Edit `.env` and fill in your values (never commit `.env` to Git):
```env
SECRET_KEY='your-unique-django-secret-key'
DEBUG=True
UNISMS_API_KEY=your_unisms_secret_key_here
UNISMS_SENDER_ID=your_approved_sender_id
UNISMS_API_URL=https://unismsapi.com/api/sms
```

### 5. Apply Database Migrations
```bash
python manage.py migrate
```

---

## 5. Configuring the SMS Provider (UniSMS)

1. Sign up and log in at [unismsapi.com](https://unismsapi.com/).
2. Verify your Philippine mobile number to activate your account and receive free starter SMS credits.
3. Go to **Developers → API keys**, create a new API key, and copy the generated Secret Key (`sk_...`) into `UNISMS_API_KEY` inside your local `.env` file.
4. Go to **Messaging → Sender IDs** in your UniSMS dashboard and copy your approved Sender ID into `UNISMS_SENDER_ID` in `.env`.

---

## 6. Running the Application

```bash
python manage.py runserver
```

Open your browser and navigate to `http://127.0.0.1:8000/`.

---

## 7. Testing Procedures & Results

### Automated Unit Tests (Mocked UniSMS)
Run the Django test suite (11 tests covering all 7 required cases, CSRF enforcement, and view rendering):
```bash
python manage.py test -v 2
```
**Result:** `Ran 11 tests — OK`

### Documented Test Cases

| # | Test Case | Expected Result | Status |
| :--- | :--- | :--- | :--- |
| 1 | Valid authorized phone number & message | Submits SMS request to UniSMS, logs `reference_id`/`queued` in `SMSLog`, displays success alert | Verified (Automated Mock) |
| 2 | Empty phone number | Rejects submission with validation error; no API call made | Verified (Automated & Live) |
| 3 | Empty message | Rejects submission with validation error; no API call made | Verified (Automated & Live) |
| 4 | Invalid phone number format (e.g., `09171234567`) | Rejects with E.164 format error message | Verified (Automated & Live) |
| 5 | Missing or incorrect API credentials | Displays safe authentication/config error without exposing secrets or tracebacks; logs `failed` | Verified (Automated & Live) |
| 6 | Provider or network error | Catches `400`/`402`/`403`/`429`/`RequestException` and displays safe failure message; logs `failed` | Verified (Automated & Live) |
| 7 | Successful API response wording | Reports that SMS was *submitted* (with Reference ID & status) and clarifies carrier delivery is not yet confirmed | Verified (Automated Mock) |

---

## 8. Known Limitations

- **Sender ID Network Restriction:** Default/free UniSMS Sender IDs cannot send to Smart, TNT, or Sun numbers; sending to all Philippine networks requires a Sender ID approved for all carriers.
- **Account Credits:** Sending live SMS via UniSMS requires available SMS credits on the account.
- **Delivery Confirmation:** The application confirms API **submission** (`queued`), not final handset delivery.
- **Local SQLite Database:** Configured with `db.sqlite3` and `DEBUG=True` for local academic demonstration, not production deployment.
