# 🚀 ALX Backend GraphQL CRM – Task Scheduling with Cron & Celery

This project explores **time-based task scheduling in Django applications**, using tools such as **system cron jobs**, **django-crontab**, and **Celery with django-celery-beat**.  
It demonstrates how to automate repetitive jobs (like customer cleanup, order reminders, stock alerts, and report generation) in a **GraphQL-powered CRM system**.

---

## 📚 Overview

Cron is a time-based job scheduler in Unix-like systems, commonly used to automate tasks like backups, notifications, and system maintenance.  
In Django, task scheduling can be achieved in multiple ways:

- **System Cron + Django Commands**
- **django-crontab** (integrated with Django apps)
- **Celery + Celery Beat** for distributed, asynchronous scheduling

This project shows **hands-on examples** of each approach, focusing on **GraphQL-driven operations**.

---

## 🎯 Learning Objectives

By the end of this project, you will be able to:

- Explain what cron jobs are and their role in automation.
- Schedule jobs using system `crontab`.
- Implement recurring tasks with **django-crontab**.
- Use **Celery + django-celery-beat** for asynchronous and periodic tasks.
- Debug, monitor, and secure scheduled tasks in production.

---

## ✅ Learning Outcomes

After completing, you should be able to:

- Schedule/manage cron jobs via `crontab`.
- Write custom Django management commands.
- Use **django-crontab** for in-app scheduling.
- Configure **Celery workers + Celery Beat** for scalable job execution.
- Monitor logs and troubleshoot task failures.

---

## 🔑 Key Concepts

| Concept              | Description |
|----------------------|-------------|
| **Crontab Syntax**   | Defines schedule using 5 fields + command. |
| **System Cron + Django** | Runs Django commands on schedule using native cron. |
| **django-cron / django-crontab** | Libraries for in-app cron jobs. |
| **Celery + Celery Beat** | Distributed async task queue with periodic scheduling. |
| **Log Management**   | Redirect output to logs for monitoring/debugging. |

---

## 🛠️ Tools & Libraries

- **cron (crontab)** → Native Unix scheduler
- **django-crontab** → Django-integrated cron job management
- **Celery** → Distributed async task queue
- **django-celery-beat** → Django Admin interface for Celery periodic tasks
- **Supervisord / Systemd** → Keep Celery workers alive

---

## 🌍 Real-World Use Cases

- Auto-clean expired sessions or inactive users
- Generate daily/weekly reports
- Send order or stock reminders
- Archive logs or cleanup database
- Schedule heavy tasks during off-peak hours

---

## 📂 Project Structure

```

crm/
├── cron\_jobs/
│   ├── clean\_inactive\_customers.sh
│   ├── customer\_cleanup\_crontab.txt
│   ├── send\_order\_reminders.py
│   ├── order\_reminders\_crontab.txt
├── cron.py
├── schema.py
├── tasks.py
├── celery.py
├── settings.py
└── **init**.py

````

---

## 📝 Tasks

### 0. **Customer Cleanup Script** (System Cron)
- **File:** `clean_inactive_customers.sh`
- **Crontab:** `customer_cleanup_crontab.txt`
- Deletes inactive customers (1+ year without orders).
- Runs every **Sunday at 2:00 AM**.
- Logs output to `/tmp/customer_cleanup_log.txt`.

---

### 1. **Order Reminder Script** (System Cron + GraphQL)
- **File:** `send_order_reminders.py`
- **Crontab:** `order_reminders_crontab.txt`
- Queries **pending orders (last 7 days)** via GraphQL.
- Logs reminders daily at **8:00 AM**.
- Logs to `/tmp/order_reminders_log.txt`.

---

### 2. **Heartbeat Logger** (django-crontab)
- **File:** `crm/cron.py`
- Logs heartbeat every **5 minutes** to `/tmp/crm_heartbeat_log.txt`.
- Verifies **GraphQL endpoint availability**.

```python
CRONJOBS = [
    ('*/5 * * * *', 'crm.cron.log_crm_heartbeat'),
]
````

---

### 3. **Stock Alert Script** (django-crontab + GraphQL Mutation)

* **File:** `crm/schema.py`, `crm/cron.py`
* Mutation: **UpdateLowStockProducts**
* Restocks products with stock `< 10`.
* Runs every **12 hours**.
* Logs updates to `/tmp/low_stock_updates_log.txt`.

---

### 4. **Weekly CRM Report** (Celery + Celery Beat) ⚡ *(Optional)*

* **File:** `crm/tasks.py`
* Generates weekly report (customers, orders, revenue).
* Runs **Mondays at 6:00 AM**.
* Logs to `/tmp/crm_report_log.txt`.

---

## ⚙️ Setup & Installation

### 1. Clone the Repo

```bash
git clone https://github.com/<your-username>/alx-backend-graphql_crm.git
cd alx-backend-graphql_crm
```

### 2. Install Dependencies

```bash
pip install -r requirements.txt
```

### 3. Run Migrations

```bash
python manage.py migrate
```

### 4. Configure System Cron Jobs

```bash
crontab crm/cron_jobs/customer_cleanup_crontab.txt
crontab crm/cron_jobs/order_reminders_crontab.txt
```

### 5. Setup django-crontab

```bash
python manage.py crontab add
python manage.py crontab show
```

### 6. Run Celery (Optional)

```bash
# Start Redis (broker)
redis-server

# Start Celery worker
celery -A crm worker -l info

# Start Celery Beat scheduler
celery -A crm beat -l info
```

---

## 📊 Logs

* **Customer Cleanup:** `/tmp/customer_cleanup_log.txt`
* **Order Reminders:** `/tmp/order_reminders_log.txt`
* **Heartbeat:** `/tmp/crm_heartbeat_log.txt`
* **Stock Alerts:** `/tmp/low_stock_updates_log.txt`
* **Reports (Celery):** `/tmp/crm_report_log.txt`

