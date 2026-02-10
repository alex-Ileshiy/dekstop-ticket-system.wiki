# Ticket Support System — Project Documentation

## 1. Overview

**Ticket Support System** is an application for managing client requests in the form of tickets.  
The system simplifies communication between clients and support staff, providing centralized management of requests.

- Clients can create requests without registration, track their status, and communicate with support.
- Employees have a unified interface to view, manage, assign, and close tickets, as well as communicate internally.

---

## 2. Goals and Objectives

The main goal of the system is to provide a simple and clear tool for handling client requests. The system should:

- Allow clients to create tickets without registration.
- Provide clients access to their tickets via a unique access code.
- Give employees a centralized list of all tickets.
- Support assignment of responsible employees.
- Enable client-support messaging.
- Allow employees to leave internal notes.
- Display the current processing status of each ticket.

---

## 3. User Types

The system supports two types of users:

**Client** — a non-authorized user who creates and tracks tickets.  
**Employee** — an authorized user who processes tickets.

No other roles (e.g., administrator, manager) are included in the current version.

---

## 4. System Workflow

1. A client creates a ticket via the ticket creation form, specifying the subject and description.
2. The system assigns a unique access code and sets the status to "New."
3. The client uses the access code to find and view the ticket.
4. Employees can respond, ask clarifying questions, and update the ticket status.
5. All communication is stored in the ticket history.
6. Employees can view all tickets and assign them to themselves or other employees.
7. Internal messages are visible only to employees.

---

## 5. User Scenarios and Interface

### 5.1 Client Interface

When the application starts, an unauthorized user sees the main window with the following buttons:

- **Create Ticket**
- **Find Ticket**
- **Login** (for employees, separated from client functionality)

#### Creating a Ticket

- Client clicks **Create Ticket**.
- A form appears with fields:
  - Subject (required)
  - Description (required)
  - Contact Email (optional)
- After creation, the client receives a confirmation with a **unique access code**.

#### Searching and Viewing a Ticket

- Client clicks **Find Ticket** and enters the access code.
- If the code is invalid, an error is shown.
- If valid, the ticket opens, showing:
  - Subject
  - Creation date
  - Status
  - Problem description
  - Conversation with support
- Client can send messages to employees within the ticket.

---

### 5.2 Employee Interface

- Employee clicks **Login**, enters credentials.
- Upon successful login, the main workspace opens.

#### Ticket List

The main screen shows a table with columns:

- Ticket ID
- Subject
- Creation Date
- Status
- Assigned Employee

Employees can:

- Switch between **All Tickets** and **My Tickets**
- Sort tickets by **status** or **date**

#### Ticket Window

Selecting a ticket opens a detailed window showing:

- Subject and creation date
- Current status
- Client problem description
- List of messages

In the ticket window, employees can:

- Assign or reassign the ticket
- Change ticket status
- Send messages to clients
- Leave internal notes for other employees

All messages are displayed chronologically.

---

## 6. Access Rights and Restrictions

### Client

- Can create tickets
- Can only view their tickets by access code
- Can send messages within their ticket
- Cannot see internal employee messages
- Cannot access other clients' tickets

### Employee

- Has access to all tickets
- Can filter and sort tickets
- Can assign/reassign tickets
- Can update ticket status
- Can leave public and internal messages

---

## 7. Project Limitations and Assumptions

- No client registration is required
- Client access code recovery is not implemented
- Priorities, deadlines, and labels are not included
- Email integration is not implemented
- The system focuses on core functionality and may be extended in the future

---

## 8. Future Development (Outside Current Scope)

Possible future enhancements:

- Role-based access and permissions
- Ticket creation via email
- Email notifications
- Text search and message filtering
- Analytics and reporting
- Ticket priorities and deadlines
