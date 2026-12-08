# Online Crime Reporting System — React JS (Two Roles)

## Two user types
1. **Reporter** — creates an account, submits a crime report, checks status and reads responses.
2. **Resolver** — signs in to a separate workspace, sees all reports, reviews them, sends progress responses, and marks cases as resolved.

## Demo accounts
- Reporter: `demo@crimereport.in` / `demo123`
- Resolver: `resolver@crimereport.in` / `resolve123`
Choose the matching role on the login screen.

## Main features
- Role-based login and signup (Reporter / Resolver)
- Reporter: submit incident, choose category/date/location/priority, optional anonymous display
- Resolver: all reports queue, search/filter, report detail, send response, update status, mark resolved
- Reporter: report status, response message and activity timeline
- Dashboard statistics and notifications
- Browser Local Storage persistence
- Responsive React/Vite interface

## Run locally
1. Install Node.js LTS.
2. Extract the ZIP and open its folder in VS Code.
3. Run `npm install`
4. Run `npm run dev`
5. Open the localhost address shown by Vite.

## Important limitations
This is a frontend-only academic prototype. Data is stored in the browser's Local Storage, so both roles must use the same browser profile to see shared reports. It is not a real multi-user system across different devices. Sign-up role selection is for demonstration only; in a real deployment, resolver accounts must be created and approved by an administrator. Passwords are not securely hashed. Attachments are not uploaded, and reports are not sent to police or any authority. Do not enter real sensitive information. In India, call 112 for emergencies.

## To make it production-ready
Connect a backend (for example Node.js/Express) and MySQL database, add secure password hashing and role authorization, and use server-side notifications or email/SMS to deliver responses across devices.
