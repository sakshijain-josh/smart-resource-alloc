# Smart Resource Allocation (Office Resource Booking System)

Backend service for managing shared office resources like meeting rooms, laptops, phones, and turf.
Built with Go + Gin + GORM + PostgreSQL.

---

## ✅ Features
- Employee/Admin roles
- Resource management (Admin only)
- Booking requests with conflict detection
- Approval/Rejection/Modification workflow
- Real-time availability (30-min slots)
- Auto-release for no-show bookings
- Reminder emails (15 mins before)
- Utilization reports (Admin)

---

## ✅ Tech Stack
- Go (Golang)
- Gin (HTTP framework)
- GORM (ORM)
- PostgreSQL
- JWT Authentication (with blacklist)
- Cron jobs (reminders + auto-release)
- SMTP Email notifications

---

## ✅ Requirements
- Go >= 1.21
- PostgreSQL >= 14
- Git

---

## ✅ Setup Instructions

### 1) Clone repository
```bash
git clone https://github.com/sakshijain-josh/smart-resource-alloc.git
cd smart-resource-alloc
