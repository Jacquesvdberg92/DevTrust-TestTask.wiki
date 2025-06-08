# Get Started

Welcome! This guide will walk you through running both the **Delphi VCL Contact Manager** and the **ASP.NET Core API** parts of this project.

---

## Prerequisites

### Delphi App
- Delphi IDE (e.g. Embarcadero RAD Studio)
- Windows OS

### ASP.NET Core API
- [.NET 8 SDK](https://dotnet.microsoft.com/en-us/download/dotnet/8.0)
- Visual Studio 2022+ or VS Code
- SQL Server (Express or full) or LocalDB

---

## Running the ASP.NET Core API

1. **Open the project** in Visual Studio or VS Code.

2. **Update the database**:  
   Open the Package Manager Console and run:
   ```powershell
   Update-Database -Context AppDbContext
   ```

3. **Configure the DB connection string** in `appsettings.json` if needed:
   ```json
   "ConnectionStrings": {
     "DefaultConnection": "Server=.;Database=PersonDb;Trusted_Connection=True;"
   }
   ```

4. **Run the API**:  
   Press `F5` or run:
   ```bash
   dotnet run
   ```

5. **Access Swagger UI** at:  
   ```
   https://localhost:7262/swagger
   ```

---

## Running the Delphi Contact Manager

1. **Open the Delphi project file** (`.dproj`) in your Delphi IDE.

2. **Compile and run** the application.

3. **Default API endpoint URL** is set in the form's `FormCreate` method:
   ```pascal
   FApiUrl := 'https://localhost:7262/api/';
   ```
   Update this if your API is hosted elsewhere.

4. **Use the app to**:
   - Add, edit, and delete contacts
   - Load and save contacts from `.csv` or `.txt` files
   - Interact with the backend API to store or fetch contacts

---

## Tips
- Ensure the API URL (`FApiUrl`) in Delphi matches the actual API address.
- Both projects should use HTTPS locally to avoid connection issues.
- If hosting API on another machine, update the Delphi app's URL accordingly.

---

Feel free to open an issue if you run into problems or want to contribute!
