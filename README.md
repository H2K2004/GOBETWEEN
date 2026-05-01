# 🚗 GoBetween — Transport Booking Web Application

GoBetween is a transport booking web application built with **Django (Python)**. It connects passengers with transport companies and drivers, allowing users to book trips, track rides, and manage transportation services efficiently.

---

## 📌 Features

### 👤 Passenger
- Register and log in
- Search for transport companies and freelance drivers
- Book trips with preferred company or driver
- Track trip status in real time
- Make payments
- Submit complaints and feedback

### 🏢 Company
- Register and manage company profile
- Add and manage drivers and vehicles
- View and accept/decline trip requests
- Assign drivers to trips
- Schedule trips
- Manage driver leave requests
- Generate monthly and trip reports

### 🚗 Driver (Company)
- View assigned trips
- Mark trips as completed
- Apply for leave
- View leave status

### 🚕 Freelance Driver
- Register independently
- Accept trip requests from users and companies
- Manage their own vehicle
- View assigned and completed trips

### 🔑 Admin
- Approve/reject company, driver, and freelance driver registrations
- Manage locations and vehicle types
- View all users, complaints, and feedback

---

## 🛠️ Tech Stack

| Layer | Technology |
|-------|-----------|
| Backend | Python 3.11, Django 5.2 |
| Database | SQLite (development) |
| Frontend | HTML, CSS, Bootstrap 5 |
| Image Handling | Pillow |

---

## ⚙️ Installation & Setup

### Prerequisites
- Python 3.10 or higher
- pip
- VS Code (recommended)

### Steps

**1. Clone the repository**
```bash
git clone https://github.com/your-username/gobetween.git
cd gobetween
```

**2. Create and activate a virtual environment**
```bash
python -m venv venv

# Windows
venv\Scripts\activate

# Mac/Linux
source venv/bin/activate
```

**3. Install required packages**
```bash
pip install django pillow
```

**4. Run database migrations**
```bash
python manage.py migrate
```

**5. Create a superuser (admin account)**
```bash
python manage.py shell
```
Then paste this inside the shell:
```python
from django.contrib.auth.models import User
u = User.objects.create_superuser(username='admin', password='Admin@123', email='')
u.last_name = '1'
u.save()
exit()
```

**6. Start the development server**
```bash
python manage.py runserver
```

**7. Open in browser**
```
http://127.0.0.1:8000
```

---

## 🌐 Portal URLs

| Portal | URL |
|--------|-----|
| Homepage | http://127.0.0.1:8000/ |
| Login | http://127.0.0.1:8000/login_view |
| Admin Dashboard | http://127.0.0.1:8000/admin/ |
| Company Portal | http://127.0.0.1:8000/company/ |
| Driver Portal | http://127.0.0.1:8000/driver/ |
| Freelance Driver Portal | http://127.0.0.1:8000/freelance_driver/ |
| User/Passenger Portal | http://127.0.0.1:8000/user/ |

---

## 👥 User Roles & Login Flow

1. Register as a **Company**, **Driver**, or **Passenger**
2. Admin must **approve** Company and Driver accounts before they can log in
3. Go to **http://127.0.0.1:8000/admin/company_verify** to approve companies
4. Go to **http://127.0.0.1:8000/admin/driver_verify** to approve drivers
5. All users log in through **http://127.0.0.1:8000/login_view**

---

## 📁 Project Structure

```
gobetween/
│
├── gobetween/              # Project settings and URLs
│   ├── settings.py
│   ├── urls.py
│   └── wsgi.py
│
├── gobetween_app/          # Main application
│   ├── models.py           # Database models
│   ├── views.py            # Shared views
│   ├── user_views.py       # Passenger views
│   ├── company_views.py    # Company views
│   ├── driver_views.py     # Driver views
│   └── admin_views.py      # Admin views
│
├── templates/              # HTML templates
│   ├── user/
│   ├── company/
│   ├── driver/
│   ├── freelance_driver/
│   └── admin/
│
├── static/                 # CSS, JS, images
├── media/                  # Uploaded driver photos
├── db.sqlite3              # SQLite database
└── manage.py
```

---

## 📝 Notes

- This project uses `last_name` field on the Django User model to store approval status (`0` = pending, `1` = approved)
- Admin must add **Locations** and **Vehicle Types** before users can book trips
- Media files (driver photos) are stored in the `/media/` folder

---

## 📄 License

This project is for educational purposes.
