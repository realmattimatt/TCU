## **Table of Contents**
- [**Table of Contents**](#table-of-contents)
- [**Project Overview**](#project-overview)
  - [**Objective**](#objective)
  - [**The prototype involves:**](#the-prototype-involves)
- [**Features \& Commands**](#features--commands)
  - [**Available Commands:**](#available-commands)
  - [**Future Roadmap (What Could Be Next)**](#future-roadmap-what-could-be-next)
- [**Summary**](#summary)
- [**Technologies / Dependencies Needed and Used**](#technologies--dependencies-needed-and-used)
- [**How to Run the Application**](#how-to-run-the-application)
- [**Sample Screenshots**](#sample-screenshots)
  - [**Patient Registration \& Message Submission**](#patient-registration--message-submission)
  - [\*\* Staff Message Queue \& Completion\*\*](#-staff-message-queue--completion)
- [**Sources**](#sources)
- [**License**](#license)
- [**Project By**](#project-by)
- [**Contact**](#contact)
- [**Other Links**](#other-links)

## **Project Overview**
### **Objective**
The primary objective of this project is to build a command-line communication prototype that improves patient-to-staff communication in Transitional Care Units (TCUs) and hospital settings. By assigning each patient a unique ID and routing care requests into a centralized staff queue, the application aims to reduce missed requests and streamline bedside task tracking.

### **The prototype involves:**
* **Patient Registration & ID Generation**: Enrolling patients with validated demographic inputs and automatically generating a unique 4-digit Patient ID.
* **Patient Request Submission**: Allowing patients to submit care requests directly to the staff queue using their assigned 4-digit ID.
* **Role-Based Access Control**: Protecting patient rosters, message queues, and task completion actions behind a staff password prompt.
* **Request Status Tracking**: Displaying all incoming messages with queue index numbers and completion statuses (`Completed` vs. `Not Completed`).

## **Features & Commands**
- **Default Prototype Staff Password**: `password123` (configured for demonstration and testing purposes)

### **Available Commands:**
- `a` — **Add Patient**: Register a new patient and generate a 4-digit Patient ID.
- `m` — **Message Staff**: Submit a care request using a valid Patient ID.
- `v` — **View Messages**: Display all patient requests and completion statuses *(staff password required)*.
- `c` — **Complete Message**: Mark a specific request as completed by index *(staff password required)*.
- `p` — **View Patients**: Display all currently registered patients *(staff password required)*.
- `r` — **Remove Patient**: Remove a patient record by Patient ID.
- `q` — **Quit**: Exit the application.

### **Future Roadmap (What Could Be Next)**
While this repository demonstrates the core command-line workflow, the next phase of development focuses on turning the prototype into a full-stack web application:
- **SQL Database Persistence (SQLite / PostgreSQL):** Replace in-memory lists with relational tables for patients, staff accounts, and care requests so records persist across sessions and shift changes.
- **Staff Accounts & Role-Based Authentication:** Replace the shared demo password with individual employee accounts, hashed passwords, and role-based permissions.
- **Request Audit Logs & Live Wait-Time Tracking:** Log exact submission and completion timestamps in the database and display live elapsed wait times (to the second) on the staff dashboard.
- **Request Triage (Clinical vs. Comfort):** Separate urgent clinical needs (e.g., pain management, mobility assistance) from routine comfort requests (e.g., water, room temperature) for faster prioritization.
- **Web Front End (HTML, CSS & JavaScript):** Build an accessible, large-button bedside interface for patients and a live-updating queue dashboard for staff communicating with a Python backend API.


## **Summary**
This prototype demonstrates a practical workflow for logging, tracking, and resolving patient care requests in a Transitional Care Unit. While the current command-line version validates the core patient-staff workflow, **further development is planned** to add persistent SQLite storage, request prioritization, and a bedside web interface.

## **Technologies / Dependencies Needed and Used**
- **Python 3.x**: Core programming language used to build the application.
- **`random` (Python Standard Library)**: Used to generate unique 4-digit Patient IDs.
- **`sys` (Python Standard Library)**: Used to manage clean application exits.

## **How to Run the Application**
1. **Clone the Repository**:
   ```bash
   git clone https://github.com/realmattimatt/TCU.git
   cd TCU
   ```
2. **Run the Application**: Execute the script from your terminal (no external packages required):
   ```bash
   python tcu2.py
   ```

## **Sample Screenshots**

### **Patient Registration & Message Submission**
![Patient Registration & Menu](Images/tcu_menu.png)

### ** Staff Message Queue & Completion**
![Staff Message Queue](Images/tcu_messages.png)

## **Sources**
* Harvard CS50P (Introduction to Programming with Python)
* [Python 3 Documentation — `random`](https://docs.python.org/3/library/random.html)
* [Python 3 Documentation — `sys`](https://docs.python.org/3/library/sys.html)

## **License**
This project is licensed under the [MIT License](./LICENSE) - see the LICENSE file for details here.

## **Project By**
**Matthew Matti**

## **Contact**
For any questions or feedback, feel free to reach out to me at [mattimatt@hotmail.com](mailto:mattimatt@hotmail.com).

## **Other Links**
[TCU Source Code](/tcu2.py)
