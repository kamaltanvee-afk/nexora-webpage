# CampusEvents

CampusEvents is a college event management app with a React/Vite client and an Express/MongoDB API. Students can discover and register for events, manage teams, view attendance, results and certificates. Organizers can submit events and manage participants. Admins can moderate events, manage accounts and view platform analytics.

## Requirements

- Node.js 20.19+ or 22.12+
- MongoDB (local or hosted)

## Run locally on Windows

Keep the existing `server\.env` if you already have one. If it is missing, open a PowerShell terminal in the project folder and create it from the example:

```powershell
cd C:\Users\HP\OneDrive\Desktop\NexoraWebpage\server
if (-not (Test-Path .env)) { Copy-Item .env.example .env }
$exampleSecret = 'replace-with-a-long-random-secret'
if ((Get-Content .env | Where-Object { $_ -eq "JWT_SECRET=$exampleSecret" })) {
    $bytes = New-Object byte[] 32
    $generator = [System.Security.Cryptography.RandomNumberGenerator]::Create()
    $generator.GetBytes($bytes)
    $secret = [Convert]::ToBase64String($bytes)
    (Get-Content .env) -replace "^JWT_SECRET=$exampleSecret$", "JWT_SECRET=$secret" | Set-Content .env -Encoding Ascii
    $generator.Dispose()
}
```

Check that `server\.env` has `PORT=5000`, `MONGODB_URI=mongodb://127.0.0.1:27017/campus_events`, and a private `JWT_SECRET`. Do not replace an existing secret unless it has been exposed; if it has, create a new private secret and update this file. Never put the JWT secret in the client.

Before starting the API, confirm the local MongoDB service is running:

```powershell
Get-Service MongoDB
```

Open **Terminal 1** in VS Code and run the backend from its own folder:

```powershell
cd C:\Users\HP\OneDrive\Desktop\NexoraWebpage\server
npm install
npm run dev
```

Open **Terminal 2** in VS Code and run the frontend from its own folder:

```powershell
cd C:\Users\HP\OneDrive\Desktop\NexoraWebpage\client
npm install
npm run dev
```

Open `http://localhost:5173`. The Vite development server proxies `/api` requests to `http://localhost:5000`. Check `http://localhost:5000/api/health` to verify the API is running. `npm start` in the `server` folder starts the backend without file watching.

The usual startup steps above do **not** seed or clear the database. `npm run seed` is only for disposable demo data: it deletes existing users, events, registrations, teams, attendance, certificates, announcements and notifications before recreating demo records. Do not run it if you need to preserve data.

## Demo accounts

These demo accounts are only available after intentionally running the seed script against a disposable database.

| Role | Email | Password |
| --- | --- | --- |
| Admin | `admin@campusevents.com` | `Admin@123` |
| Organizer | `organizer1@campusevents.com` | `Org@123` |
| Student | `student1@campusevents.com` | `Student@123` |

New users can register as students or organizers. Admin accounts are created by the seed script and cannot be self-registered.

## Scripts

- Client (run inside `client`): `npm run dev`, `npm run build`, `npm run lint`
- Server: `npm run dev`, `npm start`, `npm run seed`
