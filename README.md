# SMTP Auditor Pro — Complete Phases 1–4

Includes account inventory, SQLite audit history, CSV reports, email-only combo importer, provider/MX discovery, SMTP TLS diagnostics, Google Workspace and Microsoft 365 directory lookup, and individual Google/Microsoft OAuth sign-in.

## Safety and validation
Combo import discards passwords and keeps email metadata only. The application does not bulk-test passwords or extract SMTP credentials. Admin lookup checks directory presence and suspended/enabled status; it does not prove password validity or mailbox licensing. Individual OAuth asks the account owner to authenticate directly with the provider.

## Install (Windows, Python 3.10+)
```powershell
py -3 -m venv .venv
.\.venv\Scripts\Activate.ps1
py -m pip install --upgrade pip
py -m pip install -r requirements.txt
py main.py
```

## Google Workspace admin lookup
Create a Google Cloud service account, enable Admin SDK, enable domain-wide delegation, and authorize scope `https://www.googleapis.com/auth/admin.directory.user.readonly` in Workspace Admin. Store the JSON outside this project and set `GOOGLE_SERVICE_ACCOUNT_FILE` and `GOOGLE_WORKSPACE_ADMIN`.

## Google individual OAuth
Create a Google OAuth Desktop app, configure consent and permitted users, download its client JSON outside this project, and set `GOOGLE_OAUTH_CLIENT_FILE`.

## Microsoft 365 admin lookup
Register an Entra app; add Microsoft Graph Application permission `User.Read.All`; grant admin consent; create a client secret; set `MS_TENANT_ID`, `MS_CLIENT_ID`, `MS_CLIENT_SECRET`.

## Microsoft individual OAuth
Register a public-client app, enable device-code/public-client flow, add delegated Graph permission `User.Read`, then set `MS_PUBLIC_CLIENT_ID` and `MS_TENANT_ID`.

Set environment variables in PowerShell before `py main.py`. Do not place secrets in source code, chat, screenshots, logs or reports. Use a secrets manager or protected environment variables and rotate exposed credentials.
