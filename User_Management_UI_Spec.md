# User Management Screen - UI Specification Document

## 1. Overview

| Property | Value |
|----------|-------|
| **Screen Name** | User Management |
| **Purpose** | Allow administrators to view, create, and edit user accounts in the system. |
| **Audience** | Admin, SuperAdmin users |
| **Access URL** | `/admin/users` (suggested) |

---

## 2. Functional Requirements

### 2.1 User List (Left Panel)
- Display all users in a sortable data table.
- Columns: `ID`, `User Name`, `Email`, `Enabled`.
- Support ascending/descending sort on each column via clickable column headers.
- Clicking a row loads the user's details into the **User Form** (Right Panel) for editing.

### 2.2 Hide Disabled Users
- A checkbox labeled **"Hide Disabled User"** filters the list to show only users where `Enabled = true`.
- Default state: **Checked** (disabled users hidden on initial load).
- When unchecked, all users (enabled and disabled) are displayed.

### 2.3 Create New User
- A button labeled **"+ New User"** clears the right panel form and switches it to "New User" mode.
- The form fields are emptied, and the title changes to **"New User"**.

### 2.4 Save User
- A button labeled **"Save User"** persists the form data.
- If the form is in **"New User"** mode → creates a new user.
- If the form is in **"Edit User"** mode → updates the existing user.
- After successful save, the user list refreshes to reflect changes.

---

## 3. UI Components Detail

### 3.1 Top Action Bar

| Component | Type | Label / Text | Behavior |
|-----------|------|--------------|----------|
| New User Button | Button | `+ New User` | Blue background, white text. Clears form and sets mode to "New User". |
| Hide Disabled Checkbox | Checkbox | `Hide Disabled User` | Checked by default. Toggles visibility of disabled users in the list. |
| Save User Button | Button | `Save User` | Blue background, white text. Validates form and submits data. |

### 3.2 User List Table

| Column | Data Type | Sortable | Notes |
|--------|-----------|----------|-------|
| ID | Integer | Yes | Unique identifier. Default sort: ascending. |
| User Name | String | Yes | Login username. |
| Email | String | Yes | User's email address. |
| Enabled | Boolean | Yes | Displays `true` or `false`. |

- **Row Selection**: Clicking any row highlights it and loads the user's data into the form.
- **Default State**: On first load, no row is selected; the form shows empty "New User" state OR the first user is selected (to be confirmed with Product Owner).

### 3.3 User Form (Right Panel)

Displayed when creating a new user or editing an existing one.

| Field | Component Type | Label | Required | Validation Rules |
|-------|----------------|-------|----------|------------------|
| Username | Text Input | `Username :` | Yes | Unique, 3-50 chars, alphanumeric + underscore |
| Display Name | Text Input | `Display Name :` | No | 1-100 chars |
| Phone | Text Input | `Phone :` | No | Valid phone format (E.164 recommended) |
| Email | Text Input | `Email :` | Yes | Valid email format, unique in system |
| User Roles | Dropdown / Multi-select | `User Roles :` | Yes | Options: `Guest`, `Admin`, `SuperAdmin`. Placeholder: `Select user roles...` |
| Enabled | Checkbox | `Enabled :` | No | Unchecked by default for new users. Checked by default when editing existing enabled user. |

- **Form Title**: Dynamically changes between `New User` and `Edit User` (or remains `New User` as shown in screenshot — confirm with PO).
- **Dropdown Behavior**: Clicking the "User Roles" field opens a dropdown list. Multiple roles can be selected.

---

## 4. Page Behavior & Interactions

### 4.1 Initial Load
1. User navigates to the User Management screen.
2. The user list is fetched from the backend API.
3. The list is filtered to show only **Enabled** users (because "Hide Disabled User" is checked by default).
4. The right panel form displays in **"New User"** mode with all fields empty.
5. The "Save User" button is present but will validate before submission.

### 4.2 Selecting a User to Edit
1. User clicks a row in the left table.
2. The row becomes highlighted (selected state).
3. The right panel form title updates to show the user's name (e.g., `Edit User: AdminUser`).
4. Form fields are populated with the selected user's data.
5. "Save User" button now performs an **update** operation.

### 4.3 Creating a New User
1. User clicks `+ New User` button.
2. Any selected row in the table is deselected.
3. The form title resets to `New User`.
4. All form fields are cleared.
5. "Save User" button now performs a **create** operation.

### 4.4 Saving a User
1. User fills out the form.
2. Clicks `Save User`.
3. Frontend validates all required fields and formats (email, phone).
4. If validation fails → show inline error messages below relevant fields.
5. If validation passes → send API request (POST for new, PUT/PATCH for update).
6. On success:
   - Show success toast/notification: "User saved successfully."
   - Refresh the user list.
   - If a new user was created, the list scrolls to show the new entry.
7. On error → show error message (e.g., "Username already exists").

### 4.5 Toggle Hide Disabled
1. User checks/unchecks the "Hide Disabled User" checkbox.
2. The user list immediately re-renders to show/hide disabled users.
3. If the currently selected user becomes hidden, the form resets to "New User" mode.

---

## 5. API Endpoints (Suggested)

| Action | Method | Endpoint | Description |
|--------|--------|----------|-------------|
| List Users | GET | `/api/users` | Returns all users. Support query param `?enabled=true/false`. |
| Get User | GET | `/api/users/{id}` | Returns single user details. |
| Create User | POST | `/api/users` | Creates new user. Returns created user object. |
| Update User | PUT/PATCH | `/api/users/{id}` | Updates existing user. |
| Delete User | DELETE | `/api/users/{id}` | (Optional future feature) |

---

## 6. Error Handling & Messages

| Scenario | Message / Behavior |
|----------|-------------------|
| Required field empty | "Username is required." / "Email is required." |
| Invalid email format | "Please enter a valid email address." |
| Duplicate username | "This username is already taken." |
| Duplicate email | "This email is already registered." |
| Server error (500) | "An unexpected error occurred. Please try again later." |
| Network failure | "Unable to connect to server. Check your connection." |

---

## 7. Accessibility Considerations

- All form inputs must have associated `<label>` elements.
- Color alone should not indicate status; use icons or text with color.
- Keyboard navigation: Allow Tab/Shift+Tab to move between form fields.
- Table rows should be navigable via keyboard arrows.
- Screen reader announcements for save success/failure.

---

## 8. Responsive Behavior (Future Consideration)

- On screens < 1024px: Stack the user list above the form vertically.
- On screens < 768px: Convert table to card-based layout; form becomes full-width.

---

## 9. Open Questions / TODO

1. Should the form default to "New User" or auto-select the first user in the list on load?
2. Is "User Roles" a multi-select or single-select field?
3. Are there any additional fields (e.g., Password, Created Date, Last Login) not shown in the screenshot?
4. Should there be a "Cancel" or "Reset" button on the form?
5. Is there a confirmation dialog before saving or discarding unsaved changes?

---

*Document Version: 1.0*  
*Prepared for: Software Development Team*  
*Date: 2026-05-05*
