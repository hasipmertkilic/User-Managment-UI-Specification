# USER MANAGEMENT UI SPECIFICATION

## 1. Overview
The User Management screen allows administrators to manage platform members.
* View existing users in a filterable table.
* Add new users via form.
* Assign roles to users.
* Enable or disable user accounts.

## 2. Layout

### 2.1 Toolbar (Top Section)
* **'+ New User' Button:** Used to trigger the user creation flow.
* **'Hide Disabled User' Checkbox:** A filter used to toggle the visibility of inactive users in the table.
* **'Save User' Button:** Located on the far right. This button remains disabled by default and becomes enabled only when all mandatory fields (Username, Email, and User Roles) in the creation form are valid and filled.

### 2.2 User List (Left Section)
* **Data Table:** Displays user data fetched from the database, including ID, Username, Email, and Enabled status.
* **Filtering Logic:** If the "Hide Disabled User" checkbox is checked, the table only displays users where the Enabled status is true.
* **Sorting & Searching:** Each column header contains sorting arrows and a filter icon for advanced data management.

### 2.3 Creation Form (Right Section)
* **Header:** Labeled as "New User".
* **Input Fields:**
  * **Username:** Text input for the account name.
  * **Display Name:** Text input for the user's public-facing name.
  * **Phone:** Numeric input field for contact information.
  * **Email:** Text input restricted to standard email formats.
  * **User Roles:** A multi-select dropdown with the placeholder text "Select user roles...". Options include Guest, Admin, and SuperAdmin.
  * **Enabled Checkbox:** A boolean toggle. If checked, the user is created as active (true); otherwise, inactive (false).

## 3. Behavior & Business Rules
* **Initial State:**
  * The "New User" form should be empty or reset to default values upon page load.
  * The "Hide Disabled User" checkbox should be checked by default.
  * The table should automatically fetch and display existing user records.
* **Form Validation:** The "Email" field must validate against a standard pattern (e.g., name@example.com) before the form can be submitted.
* **Visual Feedback:** When a user selects a row in the table, the row should be highlighted with a light blue background to indicate selection.
