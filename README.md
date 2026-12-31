# 💊 Pharmacy Management System (C# Desktop Application)

A desktop **Pharmacy Management System** built in **C# (.NET)** tailored for pharmacies and pharmaceutical retail operations. Designed to streamline daily store workflows, the application provides real-time medicine stock tracking, quantity and expiry management, billing, and insights into top-selling pharmaceutical items.

---

### ✨ Key Features

* **Medicine & Stock Inventory Management:** Add, update, search, and remove medicine records with real-time stock availability and quantity tracking.
* **Sales & Billing Processing:** Fast point-of-sale billing that automatically deducts sold quantities from inventory.
* **Top-Selling Analytics:** Identifies high-demand and top-selling medicines to support smarter restocking decisions.
* **User-Friendly Desktop Interface:** Structured Windows desktop GUI designed for quick navigation by pharmacists and store staff.

---

### 🛠️ Tech Stack & Tools

* **Language:** C# (`.cs`)
* **Framework:** .NET Framework / .NET (Windows Forms / WPF)
* **Database:** SQL Server / LocalDB (`ADO.NET` / `System.Data.SqlClient`)
* **IDE:** Visual Studio

---

### 📂 What to Upload vs. Ignore
*(Make sure your repository includes a Visual Studio `.gitignore` so compiled `bin/` and `obj/` folders are excluded from GitHub.)*

---

### 🚀 How to Run

1. **Clone the repository:**
   ```bash
   git clone https://github.com
   cd pharmacy-management-system-csharp
   ```
2. **Open in Visual Studio:**
   * Double-click the `.sln` (Solution) file to open the project in **Visual Studio**.
3. **Configure Database Connection (if applicable):**
   * Attach or execute the included `.sql` database script in **SQL Server Management Studio (SSMS)** / LocalDB and update the connection string in `App.config` or your database helper class.
4. **Build & Launch:**
   * Press **`F5`** (or click **Start**) in Visual Studio to build and run the application.
