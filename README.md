# Campus Guild v3 - Functional Student Skill Exchange Platform

Campus Guild is a student-to-student skill exchange platform prototype with role-based login, service listings, order requests, admin approval, payment workflow, provider dashboard, student dashboard, and a privacy-aware support bot.

## Demo / local login accounts

Student quick login:
- Email: student@campusguild.test
- Password: student123

Provider quick login:
- Email: provider@campusguild.test
- Password: provider123

Private admin login:
- Email: admin@campusguild.test
- Password: 159300

Admin quick login is intentionally not displayed on the login screen.

## Main features

- Student, provider, and admin role dashboards
- Admin controls for users, services, orders, payments, and complaints
- User verification and blocking
- Service verification and deactivation
- Provider service publishing
- Student order request form
- Admin payment request workflow
- JazzCash/EasyPaisa payment instruction placeholder through admin workflow
- Payment proof submission by student
- Admin payment verification before provider starts work
- 15% Campus Guild platform fee calculation
- Order tracking with IDs such as CG-1024
- Privacy-aware support bot that blocks personal contact sharing
- Forgot Password flow using Firebase Authentication password reset email
- Order-based Admin Chat for payment instructions, support notes, and complaint communication
- LocalStorage mode for demo and Firebase-ready mode for shared database

## Run in VS Code

1. Extract this ZIP.
2. Open the extracted folder in VS Code.
3. Install the Live Server extension.
4. Right click `index.html`.
5. Click `Open with Live Server`.

Alternative:

```bash
python -m http.server 5500
```

Open:

```text
http://localhost:5500
```

## Deploy on Netlify

For a simple frontend/localStorage demo:

1. Extract the ZIP.
2. Go to Netlify.
3. Add new project / deploy manually.
4. Drag and drop the extracted folder, not the ZIP file.
5. Netlify will provide a live URL.

## Firebase live database mode

This ZIP already includes the Firebase Web App config for project `mpusguild` and `enabled: true` is set in `firebase-config.js`. Before live use, complete these Firebase Console steps:

1. Enable Authentication > Sign-in method > Email/Password.
2. Create Firestore Database.
3. Open Firestore Rules, paste the contents of `firestore.rules`, and publish.
4. Open the website, click Signup, use email `admin@campusguild.test` and password `159300`. Select any visible role; the code will assign admin role because the email is listed in `adminEmails`.
5. After signup, log in with:
   - Email: `admin@campusguild.test`
   - Password: `159300`

If Firebase Auth/Firestore are not enabled, the site will show Firebase/login errors until those Firebase services are configured.

## Payment workflow in the prototype

1. Student requests an order.
2. Admin reviews it.
3. Admin clicks `Send payment request`.
4. Student sees payment request and submits proof.
5. Admin clicks `Verify payment & approve`.
6. Provider sees the approved order and starts work.

Actual JazzCash/EasyPaisa numbers are not published publicly. Admin shares payment instructions privately through the platform workflow.


## Forgot Password

The login modal now includes a **Forgot password?** button. In Firebase live mode, the user writes their email in the email field and clicks the button. Firebase Authentication sends the password reset email. This requires Email/Password Authentication to be enabled in Firebase Console.

## Admin Chat / Payment Instructions

Orders now include an order-based **Admin chat** thread. Admin can open the order from the Orders or Payments tab and send JazzCash/EasyPaisa payment instructions privately. Students/providers can message admin from their order dashboard, but privacy filtering blocks personal contact information for non-admin users.
