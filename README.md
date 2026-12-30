# TeamPulse v2 — Full README

A real, tested, working app with three separate roles.

## Structure

```
teampulse_v2/
├── app.py              # BACKEND — Flask API, database, auth, all logic
├── requirements.txt
├── Procfile
├── frontend/
│   └── index.html      # FRONTEND — everything the browser shows
└── data/                # created automatically at runtime
```

## The three roles

**1. Boss / Owner (signs up)**
- Signs up with name, company, email, password, and number of employees
- Logs in afterward with email + password
- Adds employees (sets their username + password) — capped at the number
  they chose at signup
- Sees the live dashboard, recordings (filterable per employee), and settings
- Cannot exceed their employee limit

**2. Employee (never signs up — only logs in)**
- Logs in with the username + password the boss set for them
- Lands ONLY on a screen-share page — no access to the dashboard or anyone
  else's data
- Starts/stops sharing their screen; captures happen automatically at the
  interval the boss configured

**3. Admin — you, the site owner**
- Log in on the same "Owner / Manager" login form using username `admin`
  and password `admin`
- See every customer (company) that has signed up, their employee usage,
  and their validity/expiry date
- Edit any customer's validity date — if it's in the past, that customer
  (boss AND all their employees) is immediately locked out of login with a
  clear "Validity expired" message, until you extend it again

## Features confirmed working (tested before delivery)

- Employee limit enforcement (can't add more than the plan allows)
- Wrong password → "Incorrect password" message, both boss and employee login
- Validity expiration → blocks login for boss and every employee under that
  account, with a clear message
- Admin can view all accounts and edit validity — tested end to end
- All timestamps stored and displayed in **IST (Indian Standard Time)**
- Configurable screenshot interval: 15 seconds (default) or a custom number,
  set per account in Settings
- Configurable data retention (auto-delete after N days) — real background
  job, not just a setting that does nothing
- Recordings page has a per-employee filter dropdown

## Setup

```
pip install -r requirements.txt
python app.py
```

Opens at `http://localhost:5000`. To test on a second device on the same
WiFi, use the local IP address printed in your terminal.

## Deploying to a real public URL (Render)

Same process as before:
1. Push this folder's contents to a GitHub repo (root level — app.py should
   be directly visible, not nested in another folder)
2. On Render: New + → Web Service → connect your repo
3. Set Language to **Python 3**
4. Build Command: `pip install -r requirements.txt`
5. Start Command: `gunicorn app:app --bind 0.0.0.0:$PORT`
6. Deploy

## Design

Redesigned with a calmer, more professional palette — soft off-white
background, a single muted slate-navy accent color, minimal borders, no
loud colors. Built to feel closer to a real B2B SaaS product than a demo.
