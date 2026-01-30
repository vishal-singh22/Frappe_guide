# ERPNext Quick Reference Guide
## Complete Demo Setup & Presentation Guide

**Site Name:** demo.localhost  
**Version:** Frappe 15 / ERPNext  
**Location:** ~/frappe-demo1

---

## 📋 TABLE OF CONTENTS

1. [Prerequisites & Installation](#prerequisites--installation)
2. [Frappe Bench Setup](#frappe-bench-setup)
3. [ERPNext Installation](#erpnext-installation)
4. [Custom App Creation](#custom-app-creation)
5. [Quick Start Commands](#quick-start-commands)
6. [Initial Setup](#initial-setup)
7. [Create Demo Data](#create-demo-data)
8. [Custom App Setup](#custom-app-setup)
9. [Manager Presentation Flow](#manager-presentation-flow)
10. [Common Operations](#common-operations)
11. [Troubleshooting](#troubleshooting)
12. [API Reference](#api-reference)

---

## 💻 PREREQUISITES & INSTALLATION

### System Requirements
- **OS:** Ubuntu 20.04 / 22.04 / 24.04 (or WSL2 on Windows)
- **RAM:** Minimum 4GB (8GB recommended)
- **Disk Space:** 10GB free space
- **Python:** 3.10 or 3.11
- **Node.js:** 18.x or 20.x

---

### Step 1: Update System

```bash
# Update package lists
sudo apt-get update

# Upgrade existing packages
sudo apt-get upgrade -y
```

---

### Step 2: Install Required Packages

```bash
# Install Python and dependencies
sudo apt-get install -y \
    python3-dev \
    python3-pip \
    python3-setuptools \
    python3-venv \
    software-properties-common \
    build-essential

# Install Git
sudo apt-get install -y git

# Install Redis (for caching and queuing)
sudo apt-get install -y redis-server

# Install MariaDB (database)
sudo apt-get install -y mariadb-server mariadb-client libmysqlclient-dev

# Install other dependencies
sudo apt-get install -y \
    libffi-dev \
    libssl-dev \
    curl \
    nginx \
    supervisor \
    xvfb \
    libfontconfig \
    wkhtmltopdf
```

---

### Step 3: Configure MariaDB

```bash
# Secure MariaDB installation
sudo mysql_secure_installation
```

**When prompted:**
- Enter current password for root: `[Press Enter]`
- Set root password? `Y`
- New password: `[your_password]`
- Re-enter password: `[your_password]`
- Remove anonymous users? `Y`
- Disallow root login remotely? `Y`
- Remove test database? `Y`
- Reload privilege tables? `Y`

**Configure MariaDB for Frappe:**

```bash
# Edit MariaDB configuration
sudo nano /etc/mysql/my.cnf
```

**Add this at the end of the file:**

```ini
[mysqld]
character-set-client-handshake = FALSE
character-set-server = utf8mb4
collation-server = utf8mb4_unicode_ci

[mysql]
default-character-set = utf8mb4
```

**Save and exit:** `Ctrl+X`, then `Y`, then `Enter`

**Restart MariaDB:**

```bash
sudo service mysql restart
```

---

### Step 4: Install Node.js (v18)

```bash
# Add NodeSource repository
curl -fsSL https://deb.nodesource.com/setup_18.x | sudo -E bash -

# Install Node.js
sudo apt-get install -y nodejs

# Verify installation
node -v   # Should show v18.x.x
npm -v    # Should show npm version
```

---

### Step 5: Install Yarn

```bash
# Install Yarn globally
sudo npm install -g yarn

# Verify installation
yarn --version
```

---

## 🛠️ FRAPPE BENCH SETUP

### Step 1: Install Frappe Bench

```bash
# Install bench using pip3
sudo pip3 install frappe-bench

# Verify installation
bench --version
```

---

### Step 2: Initialize Frappe Bench (Version 15)

```bash
# Navigate to home directory
cd ~

# Initialize bench for Frappe v15
bench init --frappe-branch version-15 frappe-demo1

# This will take 5-10 minutes
# It downloads Frappe framework and sets up the environment
```

**What happens:**
- Creates `frappe-demo1` directory
- Downloads Frappe Framework v15
- Sets up Python virtual environment
- Installs all dependencies
- Creates necessary folders

---

### Step 3: Navigate to Bench Directory

```bash
cd ~/frappe-demo1
```

---

### Step 4: Create a New Site

```bash
# Create site named "demo.localhost"
bench new-site demo.localhost

# When prompted:
# MySQL root password: [enter your MariaDB root password]
# Administrator password: [create a password for ERPNext admin]
```

**Remember these credentials:**
- **Site:** demo.localhost
- **Username:** Administrator
- **Password:** [your_admin_password]

---

## 📦 ERPNEXT INSTALLATION

### Step 1: Get ERPNext App

```bash
# Make sure you're in frappe-demo1 directory
cd ~/frappe-demo1

# Download ERPNext v15
bench get-app --branch version-15 erpnext

# This will take 5-10 minutes
```

---

### Step 2: Install ERPNext on Site

```bash
# Install ERPNext on demo.localhost
bench --site demo.localhost install-app erpnext

# This will take 2-3 minutes
```

---

### Step 3: Start Bench

```bash
# Start bench (development mode)
bench start
```

**You should see:**
```
Starting webserver...
Starting scheduler...
Starting worker...
Starting socketio...
Listening on http://0.0.0.0:8000
```

**Access ERPNext:**
- Open browser: `http://localhost:8000`
- Login: `Administrator` / `[your_admin_password]`

---

### Step 4: Complete Setup Wizard

**After first login, you'll see the Setup Wizard:**

1. **Language:** English
2. **Country:** India
3. **Timezone:** Asia/Kolkata
4. **Currency:** INR

5. **Company Setup:**
   - Company Name: `Your Company Name`
   - Company Abbreviation: `YCN`
   - Financial Year: `2025-26`

6. **Select Domains:**
   - Check: Distribution, Manufacturing, Retail, Services

7. **Brand:**
   - Upload logo (optional)
   - Brand name: `Your Company`

8. **Add Users:** (Skip for now)

9. **Complete Setup**

**Now you're in ERPNext!** 🎉

---

## 🎨 CUSTOM APP CREATION

### Step 1: Create Custom App

```bash
# Stop bench first (Ctrl+C)
# Then create app

cd ~/frappe-demo1
bench new-app custom_showcase
```

**When prompted, enter:**
- **App Title:** `Custom Showcase`
- **App Description:** `Custom app for manager demo`
- **Publisher:** `Your Name`
- **Email:** `your.email@company.com`
- **Icon:** `octicon octicon-file-directory`
- **Color:** `blue`
- **License:** `MIT`

---

### Step 2: Install Custom App on Site

```bash
bench --site demo.localhost install-app custom_showcase
```

---

### Step 3: Create Custom DocType (Project Task Tracker)

**Option A: Via UI (Recommended for demo)**

1. Start bench: `bench start`
2. Open browser: `http://localhost:8000`
3. Search: `New DocType`
4. Create with fields from demo data section

**Option B: Via Console**

```bash
bench --site demo.localhost console
```

```python
import frappe

doc = frappe.get_doc({
    "doctype": "DocType",
    "name": "Project Task Tracker",
    "module": "Custom Showcase",
    "custom": 0,
    "is_submittable": 0,
    "track_changes": 1,
    "fields": [
        {"fieldname": "task_name", "label": "Task Name", "fieldtype": "Data", "reqd": 1},
        {"fieldname": "project", "label": "Project", "fieldtype": "Link", "options": "Project", "reqd": 1},
        {"fieldname": "column_break_1", "fieldtype": "Column Break"},
        {"fieldname": "assigned_to", "label": "Assigned To", "fieldtype": "Link", "options": "User"},
        {"fieldname": "section_break_1", "fieldtype": "Section Break"},
        {"fieldname": "description", "label": "Description", "fieldtype": "Text Editor"},
        {"fieldname": "section_break_2", "fieldtype": "Section Break"},
        {"fieldname": "status", "label": "Status", "fieldtype": "Select", "options": "Open\nIn Progress\nCompleted\nCancelled", "default": "Open"},
        {"fieldname": "priority", "label": "Priority", "fieldtype": "Select", "options": "Low\nMedium\nHigh\nCritical", "default": "Medium"},
        {"fieldname": "column_break_2", "fieldtype": "Column Break"},
        {"fieldname": "start_date", "label": "Start Date", "fieldtype": "Date"},
        {"fieldname": "end_date", "label": "End Date", "fieldtype": "Date"}
    ],
    "permissions": [
        {"role": "System Manager", "read": 1, "write": 1, "create": 1, "delete": 1}
    ],
    "naming_rule": "Expression",
    "autoname": "format:TASK-{#####}"
})
doc.insert()
frappe.db.commit()
print("✓ DocType created!")
exit()
```

---

## 🚀 QUICK START COMMANDS

### Start/Stop System
```bash
cd ~/frappe-demo1

# Start bench
bench start

# Stop bench
Ctrl + C

# Restart
bench restart

# Start in background
bench start &
```

### Access Points
- **Web Interface:** http://localhost:8000
- **Login:** Administrator / [your_password]
- **Console:** `bench --site demo.localhost console`

---

## 🔧 INITIAL SETUP

### 1. Enable Developer Mode
```bash
bench --site demo.localhost set-config developer_mode 1
bench restart
```

### 2. Clear Cache (if needed)
```bash
bench --site demo.localhost clear-cache
```

### 3. Update Apps
```bash
bench update --reset
```

---

## 📊 CREATE DEMO DATA

### Method 1: Using Console (Complete Script)

```bash
bench --site demo.localhost console
```

```python
import frappe
from frappe.utils import nowdate, add_days

# ============================================
# 1. CREATE CUSTOMERS
# ============================================
customers = [
    {"customer_name": "ABC Corp", "customer_type": "Company", "customer_group": "Commercial"},
    {"customer_name": "XYZ Limited", "customer_type": "Company", "customer_group": "Commercial"},
    {"customer_name": "John Doe", "customer_type": "Individual", "customer_group": "Individual"}
]

for cust in customers:
    if not frappe.db.exists("Customer", cust["customer_name"]):
        customer = frappe.get_doc({
            "doctype": "Customer",
            "customer_name": cust["customer_name"],
            "customer_type": cust["customer_type"],
            "customer_group": cust["customer_group"],
            "territory": "All Territories"
        })
        customer.insert()

frappe.db.commit()
print("✓ Customers created!")

# ============================================
# 2. CREATE ITEMS
# ============================================
items = [
    {"item_code": "LAPTOP-001", "item_name": "Dell Laptop", "item_group": "Products", "stock_uom": "Nos", "standard_rate": 75000},
    {"item_code": "MOUSE-001", "item_name": "Wireless Mouse", "item_group": "Products", "stock_uom": "Nos", "standard_rate": 1500},
    {"item_code": "KEYBOARD-001", "item_name": "Mechanical Keyboard", "item_group": "Products", "stock_uom": "Nos", "standard_rate": 5000}
]

for item in items:
    if not frappe.db.exists("Item", item["item_code"]):
        item_doc = frappe.get_doc({
            "doctype": "Item",
            "item_code": item["item_code"],
            "item_name": item["item_name"],
            "item_group": item["item_group"],
            "stock_uom": item["stock_uom"],
            "is_stock_item": 1,
            "standard_rate": item["standard_rate"]
        })
        item_doc.insert()

frappe.db.commit()
print("✓ Items created!")

# ============================================
# 3. CREATE WAREHOUSE (if needed)
# ============================================
if not frappe.db.exists("Warehouse", "Main Store - YCN"):
    warehouse = frappe.get_doc({
        "doctype": "Warehouse",
        "warehouse_name": "Main Store",
        "is_group": 0
    })
    warehouse.insert()
    frappe.db.commit()
    print("✓ Warehouse created!")

# ============================================
# 4. SET DEFAULT WAREHOUSE FOR ITEMS
# ============================================
warehouse_name = frappe.db.get_value("Warehouse", {"warehouse_name": "Main Store"})

for item in items:
    item_doc = frappe.get_doc("Item", item["item_code"])
    item_doc.default_warehouse = warehouse_name
    item_doc.save()

frappe.db.commit()
print("✓ Warehouses set for items!")

# ============================================
# 5. CREATE PROJECTS
# ============================================
projects = [
    "Website Redesign",
    "Mobile App Development",
    "CRM Integration"
]

for proj_name in projects:
    if not frappe.db.exists("Project", proj_name):
        project = frappe.get_doc({
            "doctype": "Project",
            "project_name": proj_name,
            "status": "Open",
            "expected_start_date": nowdate(),
            "expected_end_date": add_days(nowdate(), 60)
        })
        project.insert()

frappe.db.commit()
print("✓ Projects created!")

# ============================================
# 6. GET PROJECT IDs
# ============================================
project_list = frappe.get_all("Project", fields=["name", "project_name"])
print("\nProject IDs:")
for p in project_list:
    print(f"  {p['name']} = {p['project_name']}")

# ============================================
# 7. CREATE TASKS (update project IDs)
# ============================================
# IMPORTANT: Replace PROJ-XXXX with actual project IDs from above
tasks = [
    {"project": "PROJ-0001", "task": "Homepage Design", "priority": "High", "status": "Completed"},
    {"project": "PROJ-0001", "task": "Backend Development", "priority": "Critical", "status": "In Progress"},
    {"project": "PROJ-0002", "task": "UI/UX Design", "priority": "High", "status": "In Progress"},
    {"project": "PROJ-0002", "task": "API Integration", "priority": "Medium", "status": "Open"},
    {"project": "PROJ-0003", "task": "Database Schema", "priority": "Critical", "status": "Completed"},
]

for t in tasks:
    task = frappe.get_doc({
        "doctype": "Project Task Tracker",
        "project": t["project"],
        "task_name": t["task"],
        "priority": t["priority"],
        "status": t["status"],
        "start_date": nowdate()
    })
    task.insert()

frappe.db.commit()
print("✓ Tasks created!")

print("\n" + "="*50)
print("✅ ALL DEMO DATA CREATED SUCCESSFULLY!")
print("="*50)
```

### Method 2: Via API (After API file is installed)
```python
frappe.call('custom_showcase.api.create_demo_data')
```

---

## 🎨 CUSTOM APP SETUP

### 1. Custom API File Location
**Path:** `~/frappe-demo1/apps/custom_showcase/custom_showcase/api.py`

```bash
cd ~/frappe-demo1/apps/custom_showcase/custom_showcase/
nano api.py
# Paste custom_api.py content
# Ctrl+X, Y, Enter to save
```

### 2. Client Script File Location
**Path:** `~/frappe-demo1/apps/custom_showcase/custom_showcase/public/js/project_task_tracker.js`

```bash
mkdir -p ~/frappe-demo1/apps/custom_showcase/custom_showcase/public/js
cd ~/frappe-demo1/apps/custom_showcase/custom_showcase/public/js/
nano project_task_tracker.js
# Paste JavaScript content
# Ctrl+X, Y, Enter to save
```

### 3. Update hooks.py (to include JS file)
**Path:** `~/frappe-demo1/apps/custom_showcase/custom_showcase/hooks.py`

Add this line:
```python
app_include_js = ["/assets/custom_showcase/js/project_task_tracker.js"]
```

### 4. Build and Restart
```bash
cd ~/frappe-demo1
bench build
bench restart
```

### 5. Test Custom API
```bash
bench --site demo.localhost console
```
```python
import frappe
result = frappe.call('custom_showcase.api.get_project_dashboard')
print(result)
```

---

## 🎯 MANAGER PRESENTATION FLOW

### PRE-DEMO CHECKLIST
```bash
# 1. Start bench
cd ~/frappe-demo1
bench start

# 2. Verify data exists
bench --site demo.localhost console
```
```python
import frappe
print("Customers:", frappe.db.count("Customer"))
print("Items:", frappe.db.count("Item"))
print("Projects:", frappe.db.count("Project"))
print("Tasks:", frappe.db.count("Project Task Tracker"))
exit()
```

### DEMO SCRIPT (20 Minutes)

#### PART 1: Introduction (2 min)
- Open: http://localhost:8000
- Login: Administrator
- Show dashboard and modules

#### PART 2: Standard Sales Workflow (5 min)

**Step 1 - Create Customer:**
```
Selling → Customer → New
Name: Demo Corp Ltd
Type: Company
Group: Commercial
Save
```

**Step 2 - Create Quotation:**
```
Selling → Quotation → New
Customer: Demo Corp Ltd
Valid Till: [30 days ahead]
Add Item: LAPTOP-001
Qty: 10
Save → Submit
```

**Step 3 - Convert to Sales Order:**
```
Click: Create → Sales Order
Delivery Date: [7 days ahead]
In Items table → Set Warehouse: Main Store
Save → Submit
```

**Step 4 - Create Invoice:**
```
Click: Create → Sales Invoice
Submit
```
**Note the invoice number:** ACC-SINV-2026-XXXXX

**Step 5 - Show Accounting Entry:**
```
Accounts → General Ledger
In the filter bar at top:
  - Voucher No: [paste invoice number]
  - Or use Filter button → Add Filter
```

**Result:** Shows Debit/Credit entries automatically created

---

#### PART 3: Custom Features Demo (8 min)

**Show Custom DocType:**
```
Search: Project Task Tracker
Open any task
Show: Custom fields, clean interface
```

**Show Custom Code:**
```
Open VS Code or Terminal
Show: ~/frappe-demo1/apps/custom_showcase/custom_showcase/api.py
Explain: Simple Python, our IP
```

**Test Custom API:**
```bash
bench --site demo.localhost console
```
```python
import frappe
result = frappe.call('custom_showcase.api.get_project_dashboard')
print(result)
```

**Show Client Script in Action:**
```
Open: Project Task Tracker (any task with Status = Open)
Change Status to: Completed
Watch: End date auto-fills
Show: Custom button "Mark as Completed"
```

**Create Custom Report:**
```
Reports → Report Builder
DocType: Project Task Tracker
Fields: Task Name, Project, Status, Priority
Filter: Status = Completed
Run → Export to Excel
```

---

#### PART 4: Business Case (3 min)

**Cost Comparison:**
```
ERPNext:
  License: ₹0
  Implementation: ₹3,00,000
  Hosting: ₹50,000/year
  Total Year 1: ₹3,50,000

Commercial ERP:
  License: ₹25,00,000+
  Implementation: ₹50,00,000+
  Maintenance: ₹5,00,000/year
  Total Year 1: ₹80,00,000+

SAVINGS: ₹76,50,000 (95%)
```

---

#### PART 5: Next Steps (2 min)

**Propose:**
- Phase 1: POC (1 month) - ₹50,000
- Phase 2: Customization (2 months) - ₹2,00,000
- Phase 3: Go-Live (1 month) - ₹1,00,000
- Total: 4 months, ₹3,50,000

**Ask for approval to proceed with Phase 1**

---

## 🔍 COMMON OPERATIONS

### Check Data

```python
# In console
import frappe

# List customers
frappe.get_all("Customer", fields=["name", "customer_name"])

# List items
frappe.get_all("Item", fields=["item_code", "item_name", "standard_rate"])

# List projects with IDs
frappe.get_all("Project", fields=["name", "project_name"])

# List tasks
frappe.get_all("Project Task Tracker", fields=["name", "task_name", "status", "project"])

# Get latest invoice
frappe.get_all("Sales Invoice", fields=["name", "customer", "grand_total"], order_by="creation desc", limit=1)
```

### Create Sales Workflow Quickly

```python
import frappe
from frappe.utils import nowdate, add_days

# Get first customer and item
customer = frappe.get_all("Customer", limit=1)[0].name
item = frappe.get_all("Item", limit=1)[0].name

# Create Sales Order
so = frappe.get_doc({
    "doctype": "Sales Order",
    "customer": customer,
    "delivery_date": add_days(nowdate(), 7),
    "transaction_date": nowdate(),
    "items": [{
        "item_code": item,
        "qty": 5,
        "rate": 50000,
        "delivery_date": add_days(nowdate(), 7),
        "warehouse": "Main Store - YCN"  # Adjust company abbreviation
    }]
})
so.insert()
so.submit()
print(f"Sales Order created: {so.name}")

# Create Invoice from SO
invoice = frappe.get_doc({
    "doctype": "Sales Invoice",
    "customer": customer,
    "posting_date": nowdate(),
    "items": [{
        "item_code": item,
        "qty": 5,
        "rate": 50000,
        "warehouse": "Main Store - YCN"
    }]
})
invoice.insert()
invoice.submit()
print(f"Invoice created: {invoice.name}")

frappe.db.commit()
```

### Delete Demo Data (Clean Slate)

```python
import frappe

# Delete in reverse order (child before parent)
for doctype in ["Sales Invoice", "Sales Order", "Quotation", "Project Task Tracker", "Task", "Project"]:
    docs = frappe.get_all(doctype)
    for doc in docs:
        try:
            frappe.delete_doc(doctype, doc.name, force=1)
        except:
            pass
    frappe.db.commit()
    print(f"✓ Deleted {doctype}")
```

---

## 🐛 TROUBLESHOOTING

### Issue: "Developer Mode required"
```bash
bench --site demo.localhost set-config developer_mode 1
bench restart
```

### Issue: "Could not find Project/Customer/Item"
**Check exact names:**
```python
frappe.get_all("Project", fields=["name", "project_name"])
# Use the 'name' field (e.g., PROJ-0001), not 'project_name'
```

### Issue: "Delivery warehouse required"
**Set default warehouse:**
```python
item = frappe.get_doc("Item", "LAPTOP-001")
item.default_warehouse = "Main Store - YCN"
item.save()
frappe.db.commit()
```

### Issue: Bench won't start
```bash
# Check if already running
ps aux | grep bench

# Kill existing process
pkill -f "bench serve"

# Start fresh
bench start
```

### Issue: "Permission denied"
```python
# Use ignore_permissions
doc.insert(ignore_permissions=True)
```

### Issue: Changes not reflecting
```bash
# Clear cache
bench --site demo.localhost clear-cache

# Rebuild assets
bench build

# Hard reload browser (Ctrl+Shift+R)
```

---

## 🔌 API REFERENCE

### REST API Basics

**Generate API Keys:**
```
User Menu → My Settings → API Access → Generate Keys
```

**Basic Request:**
```bash
curl -X GET \
  'http://localhost:8000/api/resource/Customer' \
  -H 'Authorization: token API_KEY:API_SECRET'
```

### Python API Testing Script

**Location:** `~/api_demo.py`

```bash
cd ~
python3 api_demo.py
```

### Custom API Endpoints

**Get Project Dashboard:**
```python
frappe.call('custom_showcase.api.get_project_dashboard')
```

**Create Demo Data:**
```python
frappe.call('custom_showcase.api.create_demo_data')
```

**Get Customer Analytics:**
```python
frappe.call('custom_showcase.api.get_customer_analytics', {'customer': 'ABC Corp'})
```

**Sales Workflow:**
```python
import json
items = [{"item_code": "LAPTOP-001", "qty": 2, "rate": 75000}]
frappe.call('custom_showcase.api.create_sales_workflow', {
    'customer': 'ABC Corp',
    'items_data': json.dumps(items)
})
```

---

## 📝 USEFUL QUERIES

### Get System Info
```python
import frappe
print("Site:", frappe.local.site)
print("User:", frappe.session.user)
print("Company:", frappe.defaults.get_user_default("Company"))
```

### Count Records
```python
for dt in ["Customer", "Item", "Sales Order", "Sales Invoice", "Project"]:
    print(f"{dt}: {frappe.db.count(dt)}")
```

### Last 5 Transactions
```python
for doc in ["Sales Order", "Sales Invoice"]:
    records = frappe.get_all(doc, 
        fields=["name", "creation"], 
        order_by="creation desc", 
        limit=5
    )
    print(f"\n{doc}:")
    for r in records:
        print(f"  {r.name} - {r.creation}")
```

---

## 🎓 KEY TALKING POINTS FOR MANAGER

### Benefits
- ✅ **95% cost savings** (₹76.5 lakhs Year 1)
- ✅ **Full ownership** - code, data, IP
- ✅ **No vendor lock-in** - migrate anytime
- ✅ **Unlimited users** - no per-seat fees
- ✅ **Complete customization** - adapt to our needs
- ✅ **Active community** - 100,000+ users
- ✅ **Modern tech** - Python, easy to hire for

### Addressing Concerns

**"Is open source reliable?"**
- 16 years in market (since 2008)
- 10,000+ companies globally
- Used by Fortune 500 companies
- Regular security updates

**"What about support?"**
- Active forum (50,000+ topics)
- Paid support from Frappe available
- We control fixes (have source code)
- Python developers easily available

**"Can it scale?"**
- Handles 100,000+ transactions/day
- Multi-company, multi-currency
- Used by large enterprises
- Horizontal scaling supported

**"Integration?"**
- Full REST API
- Webhooks for automation
- Connect to any system
- No vendor API fees

---

## 📞 QUICK COMMANDS CHEAT SHEET

```bash
# Start/Stop
bench start                           # Start bench
bench restart                         # Restart all services
bench --site demo.localhost migrate   # Run database migrations

# Console
bench --site demo.localhost console   # Python console

# Cache/Build
bench --site demo.localhost clear-cache   # Clear cache
bench build                               # Build JS/CSS assets

# Config
bench --site demo.localhost set-config developer_mode 1
bench --site demo.localhost get-config

# Backup/Restore
bench --site demo.localhost backup
bench --site demo.localhost restore /path/to/backup

# App Management
bench get-app [app-name]              # Download app
bench --site demo.localhost install-app [app-name]

# Update
bench update --reset                  # Update all apps
```

---

## 🎯 SUCCESS CHECKLIST

Before Demo:
- [ ] Bench is running
- [ ] Demo data created (customers, items, projects, tasks)
- [ ] Custom API file added
- [ ] Client script working
- [ ] At least 1 complete sales workflow done
- [ ] Know your invoice number for GL demo
- [ ] VS Code open with code files
- [ ] Cost comparison ready
- [ ] Practiced once

During Demo:
- [ ] Confident and clear
- [ ] Show, don't just tell
- [ ] Pause for questions
- [ ] Address concerns directly
- [ ] End with clear next steps

After Demo:
- [ ] Send summary email
- [ ] Include cost comparison
- [ ] Provide timeline
- [ ] Schedule follow-up

---

## 📚 ADDITIONAL RESOURCES

- **Official Docs:** https://docs.erpnext.com
- **Frappe Framework:** https://frappeframework.com
- **Community Forum:** https://discuss.erpnext.com
- **GitHub:** https://github.com/frappe/erpnext
- **YouTube:** https://www.youtube.com/c/FrappeTech

---

## 🔖 BOOKMARKS

Save these for quick access:
- http://localhost:8000/app/customer
- http://localhost:8000/app/item
- http://localhost:8000/app/sales-order
- http://localhost:8000/app/sales-invoice
- http://localhost:8000/app/project
- http://localhost:8000/app/project-task-tracker
- http://localhost:8000/app/query-report/General%20Ledger

---

**Document Version:** 1.0  
**Last Updated:** January 2026  
**Site:** demo.localhost  
**Base Path:** ~/frappe-demo1

---

# 🚀 YOU'RE READY! GO GET THAT APPROVAL! 🎯
