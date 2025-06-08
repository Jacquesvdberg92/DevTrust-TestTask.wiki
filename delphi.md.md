
# DevTrust Contact Manager Code Explanation

## Overview
This Delphi VCL application is a contact manager that interacts with a RESTful API to fetch, add, delete, filter, load, export, and push contacts. It uses a TStringGrid to display contacts and communicates with a local API via HTTP calls.

---

## Main Components

### TfrmContactManager (Form)
- **sgContactDisplay**: TStringGrid to display contacts.
- **Buttons**: For adding, deleting, filtering contacts.
- **Dialogs**: SaveDialog and OpenDialog for exporting and loading CSV files.
- **Menu**: For fetching, pushing contacts, exporting, loading files, and exiting the app.
- **Edit boxes**: For filter input (First Name, Last Name, City).

---

## Key Procedures and Their Functions

### FormCreate
- Initializes the grid with 5 columns (including a hidden ID).
- Sets column headers: No., First Name, Last Name, City, Address Line.
- Configures grid options and column widths.

### btnDeleteClick
- Deletes the selected contact both locally in the grid and remotely via API call.
- Sends HTTP DELETE to `https://localhost:7262/api/person/{PersonId}`.
- On success, removes the contact row from the grid and renumbers the "No." column.

### btnFilterClick
- Sends a POST request with JSON filters (firstName, lastName, city) to fetch filtered contacts.
- URL: `https://localhost:7262/api/person/query`.
- Parses JSON response and populates the grid with filtered results.

### mnuExitClick
- Closes the form/application.

### mnuExportClick
- Saves contacts displayed in the grid to a CSV file.
- Only saves visible columns (First Name, Last Name, City, Address Line).

### mnuFetchContactsClick
- Fetches all contacts from the API by sending an empty JSON object to the `person/query` endpoint.
- Parses JSON response and displays all contacts in the grid.

### mnuLoadFileClick
- Loads contacts from a CSV or text file.
- Parses CSV rows and populates the grid.

### mnuPushAPIContactsClick
- Sends all contacts currently in the grid to the API in bulk.
- Constructs a JSON array of person objects and posts it to `person/bulk` endpoint.

### SendPersonToAPI
- Sends a single contact (person) to the API using a POST request.
- Handles creating the JSON object with nested address information.

---

## Data Structure in Grid

| Column Index | Description           | Notes               |
|--------------|-----------------------|---------------------|
| 0            | No. (row number)       | Auto-generated      |
| 1            | First Name             | From contact data   |
| 2            | Last Name              | From contact data   |
| 3            | City                   | Nested in Address   |
| 4            | Address Line           | Nested in Address   |
| 5            | Person ID (hidden)     | Used for API calls  |

---

## API Endpoints Used
- **GET/POST** `https://localhost:7262/api/person/query` — Query contacts (all or filtered).
- **POST** `https://localhost:7262/api/person` — Add a single contact.
- **POST** `https://localhost:7262/api/person/bulk` — Add multiple contacts in bulk.
- **DELETE** `https://localhost:7262/api/person/{PersonId}` — Delete a contact by ID.

---

## AddContactForm Unit

This unit defines the form used to add a new contact. It includes various input fields and validation logic to ensure the correctness of user input before the contact is accepted.

### Components
- **Labels:** Display field names (`FirstName`, `LastName`, `City`, `AddressLine`)
- **Edit Boxes:** For user to enter contact information (`edtFirstName`, `edtLastName`, `edtCity`, `edtAddressLine`)
- **Buttons:** `btnOk` to confirm adding, `btnCancel` to abort.

## Summary
This application provides a user interface to manage contacts with a backend API. It supports basic CRUD operations and import/export via CSV files, with network communication handled using `THTTPClient` and JSON serialization/deserialization.

