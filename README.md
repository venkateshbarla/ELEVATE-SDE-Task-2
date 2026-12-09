# CredVault — Certificate Issuing & Verification Platform

**Elevate Skills SDE Internship · Task 2 · Frontend Development**

CredVault is a responsive frontend prototype for requesting, tracking, and verifying certificates, with a lightweight admin workspace for reviewing applications and managing issued certificates.

## Tech stack
- React + Vite
- React Router for page navigation
- Lucide React icons
- CSS (responsive layouts)
- Browser `localStorage` for demo persistence — no backend or database

## Pages implemented
| Route | Page | Features |
|---|---|---|
| `/` | Home | CredVault title/tagline and navigation to all public services |
| `/request` | Request Certificate | Name, phone, gender, city, state dropdown, validation, success message and generated Application ID |
| `/track` | Track Application | Search by Application ID; applicant name, status and submission date; not-found state |
| `/verify` | Verify Certificate | Search by Certificate ID; name, phone, issue date and Valid/Revoked state; not-found state |
| `/admin/login` | Admin Login | Demo login validation (`admin` / `admin`) |
| `/admin/applications` | Applications | Application table, status filters, Issue and Reject actions |
| `/admin/certificates` | Certificates | Issued certificate table, status filters and Revoke action |

## Run locally

**Requirements:** Node.js 18+ and npm.

```bash
npm install
npm run dev
```

Open the local URL printed by Vite (usually `http://localhost:5173`).

To create a production build:

```bash
npm run build
npm run preview
```

## Demo credentials

- Username: `admin`
- Password: `admin`

## Demo data

The app starts with sample applications and one sample certificate:
- Application IDs: `APP-0001`, `APP-0002`, `APP-0003`
- Certificate ID: `CERT-2026-001`

New applications and admin changes are saved in the browser's localStorage. Approving an application creates a demo certificate. Revoking a certificate updates its public verification status. Use a fresh browser profile or clear localStorage to restore the original sample data.

## Screenshots

The following page preview screenshots are included in `screenshots/` for the required README documentation.

### 1. Home Page
![CredVault Home](screenshots/01-home.png)

### 2. Request Certificate
![Request Certificate](screenshots/02-request.png)

### 3. Track Application
![Track Application](screenshots/03-track.png)

### 4. Verify Certificate
![Verify Certificate](screenshots/04-verify.png)

### 5. Admin Login
![Admin Login](screenshots/05-admin-login.png)

### 6. Admin Applications
![Admin Applications](screenshots/06-applications.png)

### 7. Admin Certificates
![Admin Certificates](screenshots/07-certificates.png)

> Before final submission, replace these page previews with fresh screenshots captured from your running application if your internship evaluator expects direct browser captures.

## GitHub submission

Create a public repository named **`ELEVATE-SDE-Task-2`**, then push this project:

```bash
git init
git add .
git commit -m "Build CredVault frontend for Elevate SDE Task 2"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/ELEVATE-SDE-Task-2.git
git push -u origin main
```

Replace `YOUR-USERNAME` with your GitHub username. Add the seven screenshots to the `screenshots/` folder and update the table above before submitting the repository URL.

## Scope note

This is a frontend-only task implementation using dummy data, as requested in the SRS. Authentication is a demo-only client-side check; it is not secure production authentication. No API, backend, or database is connected.
