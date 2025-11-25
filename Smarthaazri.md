# **🚀 AGILE PRODUCT BLUEPRINT — FULL HRMS SYSTEM**

---

# **1\. PRODUCT VISION**

A modular, scalable, mobile-first HRMS for SMEs and mid-size companies that covers attendance, payroll, documents, onboarding, leaves, roles, HR workflows, and analytics.

---

# **2\. HIGH-LEVEL FEATURES (EPICS)**

These are the backbone of the HRMS.

---

## **EPIC 1 — Authentication & User Access**

### **Features:**

* Email/Phone login

* Role-based access

* Permissions per module & sub-feature

* Password reset

* Multi-company support (future)

### **User Stories:**

1. As an employee, I want to log in securely.

2. As an admin, I want to assign roles to employees.

3. As HR, I want to restrict access for some users.

---

## **EPIC 2 — Attendance & Time Tracking (TOP PRIORITY)**

### **Features:**

* Web check-in / check-out

* Mobile app check-in with GPS

* Optional selfie capture (future add)

* Geo-fencing (radius-based)

* Shift management (day/night/rotational)

* Late/half-day/overtime rules

* Attendance corrections (employee request)

* Admin manual correction

* Daily/Monthly/Export reports

* Biometric device integration (future)

### **User Stories:**

1. As an employee, I want to check in and check out.

2. As admin, I want to see everyone's attendance.

3. As manager, I want to approve attendance correction.

4. As admin, I want to configure shifts.

5. As HR, I want attendance to calculate auto LOP.

---

## **EPIC 3 — Employee Management**

### **Features:**

* Employee profile master

* Department, designation, branch, reporting manager

* Onboarding process (document collection, tasks)

* Exit process (clearance, approvals)

### **User Stories:**

1. As HR, I want to add new employees.

2. As employee, I want to update some profile details.

3. As admin, I want to manage departments & roles.

---

## **EPIC 4 — Document Management**

### **Features:**

* Upload documents (Aadhaar, PAN, certificates)

* Admin approval/rejection

* Document versioning

* Mandatory documents list

* Expiry tracking (visa, contracts)

* Bulk upload (Excel/ZIP import)

* Secure file storage (signed URLs)

### **User Stories:**

1. As employee, I want to upload my ID proof.

2. As admin, I want to validate documents.

3. As HR, I want alerts for expiring documents.

---

## **EPIC 5 — Salary & Payroll**

### **Features:**

* Salary structure builder (Basic, HRA, PF, etc.)

* CTC templates

* Attendance-linked payroll (absent, LOP, OT)

* PF, ESI, TDS, PT calculations

* Monthly payroll run

* Payslip generation (PDF)

* Reimbursements & deductions

* Final settlement

* Multi-branch payroll management

### **User Stories:**

1. As HR, I want to calculate payroll quickly.

2. As employee, I want to download payslips.

3. As admin, I want to adjust salary components.

---

## **EPIC 6 — Leave & Holiday Management**

### **Features:**

* Leave types (CL, SL, EL, Comp-off, WFH)

* Leave balance auto-calculation

* Leave carry-forward rules

* Leave apply/approve/reject workflow

* Holiday calendar (location-wise)

* Leave encash (future)

### **User Stories:**

1. As employee, I want to apply for leave.

2. As manager, I want to approve leave.

3. As admin, I want to set yearly leave policies.

---

## **EPIC 7 — Timesheets & Projects**

(optional but common in HRMS)

### **Features:**

* Project/task time logging

* Manager approval

* Timesheet reports

* Link to payroll (billable hours, extra hours)

### **User Stories:**

1. As employee, I want to log my daily tasks.

2. As manager, I want to review my team’s timesheets.

---

## **EPIC 8 — Roles, Permissions & Workflow Engine**

### **Features:**

* Role-based permissions

* Feature-level permissions (view/edit/delete)

* Custom workflows (future)

* Approval hierarchy builder

### **User Stories:**

1. As admin, I want to manage permissions.

---

## **EPIC 9 — Recruitment / ATS**

### **Features:**

* Job posting

* Candidate application

* Resume parsing

* Interview rounds

* HR \+ Manager evaluation

* Offer letter generation

* Auto convert to employee record

### **User Stories:**

1. As HR, I want to manage job applicants.

2. As recruiting manager, I want to rate candidates.

---

## **EPIC 10 — Performance & KPI**

### **Features:**

* KPI/OKR setting

* Review cycles

* 360-degree feedback

* Scorecard

* Link to salary increment

### **User Stories:**

1. As employee, I want to see my KPIs.

2. As manager, I want to rate my team.

---

## **EPIC 11 — Assets & Inventory**

### **Features:**

* Issue assets to employees

* Track asset return

* Damaged/lost asset tracking

### **User Stories:**

1. As admin, I want to issue assets.

---

## **EPIC 12 — Expense & Reimbursement**

### **Features:**

* Expense claims

* Bill uploads

* Multi-level approval

* Link to payroll reimbursement

### **User Stories:**

1. As employee, I want to submit expenses.

---

## **EPIC 13 — Helpdesk / HR Ticketing**

### **Features:**

* Raise ticket (IT/HR/Admin)

* Assign to department

* Resolve and close

* SLA management (future)

---

## **EPIC 14 — Notifications & Communication**

### **Features:**

* Email notifications

* In-app notifications

* Push notifications (mobile)

* Company-wide announcements

* Team announcements

---

## **EPIC 15 — Reports & Analytics**

### **Features:**

* Attendance dashboard

* Payroll dashboard

* Headcount analytics

* Leave utilization dashboard

* Attrition reports

* Custom report builder

---

## **EPIC 16 — Mobile App (React Native)**

For employees:

* Attendance (GPS, QR, selfie optional)

* Apply for leave

* View leave balance

* Download payslip

* View announcements

* View profile & documents

---

## **EPIC 17 — Settings & System Configuration**

### **Features:**

* Company details

* Work week settings

* Attendance cut-off

* Salary cycle settings

* Role/permission

* Notification settings

* Shift rules

* Document templates

---

# **✔️ 3\. SPRINT ROADMAP (AGILE RELEASE PLAN)**

Each sprint \= **2 weeks**.  
 Each sprint ends with a working version.

---

## **SPRINT 1 — Authentication \+ Basic Employee Setup**

* Login

* Roles

* Basic employee master

* Department & designation

---

## **SPRINT 2 — Attendance MVP**

* Check-in / check-out

* Attendance logs

* Monthly view

* Admin dashboard (mini)

* CSV export

---

## **SPRINT 3 — Attendance Advanced**

* GPS tracking

* Shift management

* Attendance rules

* Correction workflow

---

## **SPRINT 4 — Document Module**

* Employee upload

* Admin approval

* Document types

* Document expiry alerts

---

## **SPRINT 5 — Salary Phase 1**

* Salary structure builder

* CTC components

* Payslip template

* Employee salary view

---

## **SPRINT 6 — Salary Phase 2 (Integration \+ Compliance)**

* Attendance → payroll integration

* PF/ESI/TDS/Professional Tax

* Reimbursements

* Final salary slip (PDF)

---

## **SPRINT 7 — Leave & Holiday Management**

* Leave types

* Leave apply & approve

* Holiday calendar

---

## **SPRINT 8 — Recruitment \+ ATS Basic**

* Job posting

* Candidate pipeline

* Interview scheduling

---

## **SPRINT 9 — Role & Permission Engine**

* Page-level permissions

* Approver rules

---

## **SPRINT 10 — Performance Module**

* KPI setup

* Review cycle

* Scoring

---

## **SPRINT 11 — Assets \+ Helpdesk**

* Asset assignment

* HR ticketing

---

## **SPRINT 12 — Full Reports & Dashboards**

* Payroll dashboard

* Attendance dashboard

* Leave analytics

---

## **SPRINT 13 — Mobile App Final Phase**

* RN Attendance

* Leave

* Payslip

* Notifications

---

# **✔️ 4\. Complete Folder Structure (Highly Modular)**

### **FastAPI (Backend)**

`/src`  
  `/modules`  
     `/attendance`  
     `/documents`  
     `/salary`  
     `/employee`  
     `/leave`  
     `/ats`  
     `/performance`  
     `/auth`  
     `/roles`  
     `/notifications`  
     `/reports`  
     `/settings`  
  `/core`

### **React (Web Admin \+ Employee Panel)**

`/src/modules/attendance`  
`/src/modules/documents`  
`/src/modules/salary`  
`/src/modules/employees`  
`...`

### **React Native (App)**

`/attendance`  
`/leave`  
`/salary`  
`/profile`  
`/notifications`  
