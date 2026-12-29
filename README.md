# Hospital Management

A simple hospital system built with HTML, CSS, JavaScript, PHP and MySQL.

## Run it on XAMPP

1. Install XAMPP (PHP 7.4 or newer) from https://www.apachefriends.org.
2. Copy this `HospitalManagement` folder into XAMPP's `htdocs` folder:
   - Mac: `/Applications/XAMPP/xamppfiles/htdocs/`
   - Windows: `C:\xampp\htdocs\`
3. Start **Apache** and **MySQL** in the XAMPP control panel.
4. Open http://localhost/phpmyadmin, click **Import**, choose `database/hospital_db.sql` and run it.
5. Open http://localhost/HospitalManagement

Already imported an older copy of the database? Import `database/upgrade_visit_fee.sql` once instead,
then log in as admin and set each doctor's fee on the Staff (কর্মী) page.

The hospital's name, phone numbers, address and currency are in `config.php`.

If Apache or MySQL will not start, another program (such as Herd or DBngin) is probably
using port 80 or 3306. Stop that program, or change the port in XAMPP. If you change the
MySQL port, also change `DB_PORT` in `config.php`.

## Demo accounts

The password for all of them is `password123`.

| Role    | Email                 |
|---------|-----------------------|
| Admin   | admin@hospital.test   |
| Doctor  | doctor@hospital.test  |
| Nurse   | nurse@hospital.test   |
| Patient | patient@hospital.test |

## What each role can do

- **Visitor:** see the homepage, search doctors and compare visit fees
- **Patient:** register, book and cancel appointments, view own prescriptions and vitals
- **Doctor:** confirm, complete or cancel own appointments, view patients, write prescriptions
- **Nurse:** view appointments and patients, record vitals
- **Admin:** add doctors and nurses, set visit fees, enable or disable their accounts, view appointments
# HospitalManagement23
# HospitalManagement23
