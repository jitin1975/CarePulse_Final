# CarePulse user manual

CarePulse connects patients, hospital staff and a platform owner through three portals, and estimates sepsis risk from hourly vital signs.

> **Research prototype.** The sepsis score comes from a model trained on past ICU data. It is not a diagnostic tool and is not clinically validated. Do not use it for patient care.

The screenshots use made-up demo accounts. To install and start the app, see [Run on your computer](RUN_ON_YOUR_COMPUTER.md).

## Contents

1. [Who uses what](#1-who-uses-what)
2. [Platform owner](#2-platform-owner)
3. [Hospital administrator](#3-hospital-administrator)
4. [Doctor or other staff](#4-doctor-or-other-staff)
5. [Patient](#5-patient)
6. [Reviewing risk as a doctor](#6-reviewing-risk-as-a-doctor)
7. [Stopping access](#7-stopping-access)
8. [Troubleshooting and limits](#8-troubleshooting-and-limits)

## 1. Who uses what

| User | Portal | Local address |
|---|---|---|
| Platform owner | Owner | http://localhost:3003 |
| Hospital administrator and staff | Hospital | http://localhost:3002 |
| Patient | Patient | http://localhost:3001 |

Follow the sections in order the first time: owner, administrator, doctor, patient.

## 2. Platform owner

The owner account is created during installation. It cannot be registered from the website.

### Log in
Enter the owner email and password, then press **Log in**.

![Owner log in](user-manual/images/owner-1-login.png)

![Owner home page](user-manual/images/owner-2-home.png)

### Create a hospital
1. Open **Hospitals**.
2. Enter the hospital name, and the administrator's name and email.
3. Press **Create hospital**.

![Create a hospital form](user-manual/images/owner-3-create.png)

The administrator is emailed a temporary password. On a local setup without email, the administrator sets a password with **Forgot password** (next section).

### Disable or delete a hospital
![Hospital list](user-manual/images/owner-4-list.png)

- **Disable** pauses everyone's access to that hospital. **Enable** restores it.
- **Delete** permanently removes the hospital, its roles and its memberships. User accounts are kept.

## 3. Hospital administrator

### Set your password
1. On the Hospital portal, press **Forgot password?**
2. Enter your email and press **Send reset code**.

![Forgot password](user-manual/images/admin-1-forgot.png)

3. Enter the 6-digit code and a new password (at least 8 characters), then press **Reset password**. On a local setup the code is printed in the backend terminal.

![Reset password](user-manual/images/admin-2-reset.png)

4. Log in.

![Hospital log in](user-manual/images/admin-3-login.png)

![Administrator home page](user-manual/images/admin-4-home.png)

### Create a role
A role is a named set of permissions. Nobody except the administrator can see anything without one.

1. Open **Access & Roles** and press **Manage roles**.

![Manage roles](user-manual/images/admin-5-roles.png)

2. Type a name, such as *Doctor*, tick the permissions, and press **Create role**.

![New Doctor role](user-manual/images/admin-6-newrole.png)

| Permission | Lets the person |
|---|---|
| Patient — View | See patients who share data with them |
| Vitals — View | Open a patient's readings and scores |
| Alerts — View | See sepsis alerts |
| Alerts — Acknowledge | Mark an alert as handled |
| Staff — View / Manage | View or manage hospital staff |

![Role created](user-manual/images/admin-7-rolecreated.png)

### Approve a staff request
1. Press **Add staff**. Waiting requests are listed under **Pending requests**.
2. Choose a role and press **Approve**, or press **Reject**. A rejected person cannot request the same hospital again.

![Pending requests](user-manual/images/admin-8-requests.png)

You can also add someone yourself with **Add directly** in the same window.

### Manage staff
Use **Edit** to change a role, **Disable** to pause access, or **Remove** to end it.

![Staff list](user-manual/images/admin-9-staff.png)

## 4. Doctor or other staff

### Register
1. On the Hospital portal, press **Register**.
2. Enter your name, email and phone, then press **Continue**.

![Registration details](user-manual/images/doctor-1-register.png)

3. Choose a password and press **Continue**.

![Choose a password](user-manual/images/doctor-2-password.png)

4. Enter the 6-digit code and press **Verify**.

![Verify email](user-manual/images/doctor-3-verify.png)

### Request access to your hospital
1. Log in, find your hospital and press **Request access**.

![Find your hospital](user-manual/images/doctor-4-gate.png)

2. Wait for the administrator to approve. Press **Check again** to refresh, or **Cancel request** to withdraw.

![Request pending](user-manual/images/doctor-5-pending.png)

3. Once approved, the portal opens. One account can belong to only one hospital at a time.

![Doctor home page](user-manual/images/doctor-6-home.png)

### Add your specialization
Open the menu with your name, choose **Profile**, type your specialization and press **Save**. Patients see it when they look you up.

![Doctor profile](user-manual/images/doctor-11-profile.png)

## 5. Patient

### Register and complete your profile
Register on the Patient portal in the same three steps as above.

![Patient registration](user-manual/images/patient-1-register.png)

On first log in, enter your date of birth, gender and blood type, then press **Save and continue**.

![First-time profile](user-manual/images/patient-2-profile.png)

![Patient home page](user-manual/images/patient-3-home.png)

You can change these later with **Edit**.

![Edit profile](user-manual/images/patient-10-profile.png)

### Share your data with a doctor
1. Open **Data Sharing**, enter the doctor's email and press **Look up**.
2. Tick what to share. Vitals, scores and alerts need **Vitals — Continuous**.
3. Press **Grant access**.

![Doctor lookup](user-manual/images/patient-4-lookup.png)

![Access granted](user-manual/images/patient-5-shared.png)

### See your vitals and risk
Open **My Vitals**. The summary shows the latest risk level: **LOW**, **ELEVATED** or **HIGH**. **UNKNOWN** means the model could not produce a score; it does not mean low risk.

![My Vitals](user-manual/images/patient-6-vitals.png)

Press **Show** on **Trends / ML Analysis** for charts, or on **Readings** for the table.

![Trends](user-manual/images/patient-7-trends.png)

**The app has no form for typing in vitals yet, and no wearable is connected.** For demonstrations, readings are loaded from sample ICU data with a script (`npm run replay:vitals` in `backend/`, which needs `REPLAY_PATIENT_EMAIL` and `REPLAY_PATIENT_PASSWORD` in `backend/.env`).

### Chest X-ray and Prescription
These two pages are previews for future features. An image you choose is shown on screen only; it is not uploaded or analysed.

![Chest X-ray page](user-manual/images/patient-8-xray.png)

![Prescription page](user-manual/images/patient-9-prescription.png)

## 6. Reviewing risk as a doctor

### Patients
**Patients** lists everyone who shares data with you.

![Patient list](user-manual/images/doctor-7-patients.png)

Press **View vitals** for one patient's details, scores and readings.

![Patient detail](user-manual/images/doctor-10-patient.png)

### Alerts
An alert appears when a patient's risk reaches **HIGH**, one per patient at a time. It shows the score that triggered it and the current score. Press **Acknowledge** once you have reviewed it.

![Active alert](user-manual/images/doctor-8-alerts.png)

![Alert acknowledged](user-manual/images/doctor-12-ack.png)

### Sepsis Watch
Choose a patient to see vitals and risk hour by hour. Press **Play** or drag the slider, and pick a model to compare. The **Simulated** patients are retrospective ICU stays with made-up age and gender.

![Sepsis Watch](user-manual/images/doctor-9-watch.png)

Read the figures with care. **First alert** and **Lead time** count the first time the score crossed the alert level, which can be a false alarm long before sepsis. In the example above, the score crosses at hour 3, falls, and rises again near onset.

## 7. Stopping access

A patient opens **Data Sharing**, presses **Revoke**, and confirms with **Revoke access**. The doctor loses access immediately. **Edit** changes what is shared. A doctor can also end it with **Give up access** on the Patients page.

![Revoke access](user-manual/images/patient-11-revoke.png)

## 8. Troubleshooting and limits

| Problem | What to do |
|---|---|
| No verification code arrives | On a local setup, look for `[OTP]` in the backend terminal |
| Risk shows UNKNOWN | Check that the model service is running |
| A doctor cannot see a patient | Check the role's permissions **and** that the patient shared Vitals — Continuous |
| Logged out after reloading | Use Google Chrome |

**Limits:** the model is weak (test AUROC about 0.70) and raises many false alarms. There is no live device input, no email or push notification for alerts, and no X-ray or prescription analysis.
