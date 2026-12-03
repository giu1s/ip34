# 4 — Administration

### US-4.1: Customer Management

**As a** customs declarant,

**I want** to create and manage customer profiles in the system,

**So that** I can associate parsing templates and invoices with specific importers or consignees.

**Acceptance Criteria:**

- I can create a new customer with a name.
- I can view a list of all customers.
- I can select a customer to see which templates are configured for them.
- Each customer can have multiple templates assigned to them.

---

### US-4.2: User Authentication & Access Control

**As a** customs declarant,

**I want** to log into the system with my credentials and have access to features based on my role,

**So that** only authorized users can manage templates and access customs declaration data.

**Acceptance Criteria:**

- I can log in with a username and password.
- After login, I can access protected features like the Template Manager.
- If my session expires, I am redirected to the login page with a clear notification.
- I can log out at any time from the navigation bar.
- SuperUsers have additional permissions (e.g., deleting templates) that standard users do not.
