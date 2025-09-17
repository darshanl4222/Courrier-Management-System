Courier Management System
A modern, user-friendly desktop application for managing courier services, built with Python, CustomTkinter, and MySQL. This system provides a complete solution with role-based access for administrators, employees, and clients, all within a single, seamless interface.
Replace with an actual screenshot of your login screen.
Table of Contents
Key Features
Technologies Used
Screenshots
Prerequisites
Setup and Installation
How to Use
Default Login Credentials
Project Structure
Contributing
License
Key Features
Modern & Intuitive GUI: A visually appealing and easy-to-navigate interface built with the CustomTkinter library.
Unified Single-Window Interface: All operations and pages are managed within a single main window for a seamless user experience.
Role-Based Access Control:
Admin Dashboard: Manage users (view/delete) and view all courier records in the system.
Employee Dashboard: View active couriers and update their shipping status (e.g., "In Transit", "Delivered").
Client Dashboard: Book new courier shipments and track the status of existing ones.
Secure User Authentication: Secure login and a comprehensive registration system for all user roles.
Full Courier Lifecycle Management: Book shipments, track status history, and manage deliveries from start to finish.
Persistent Data Storage: Robust backend using a MySQL database to store user data, courier details, and tracking history.
Technologies Used
Backend: Python
GUI Framework: CustomTkinter
Database: MySQL
MySQL Connector: mysql-connector-python
Screenshots
<!-- Replace these placeholders with actual screenshots of your application -->
Admin Dashboard	Client Dashboard
Prerequisites
Before you begin, ensure you have the following installed on your system:
Python 3.7+
MySQL Server 8.0+ (with a database management tool like MySQL Workbench recommended)
Setup and Installation
Follow these steps to get the application up and running on your local machine.
1. Clone the Repository
First, clone this repository to your local machine.
code
Bash
git clone https://github.com/your-username/CourierManagementSystem.git
cd CourierManagementSystem
2. Install Required Python Libraries
Open your terminal or command prompt and install the necessary Python packages.```bash
pip install customtkinter
pip install mysql-connector-python
code
Code
*(For a more robust setup, you can create a `requirements.txt` file and use `pip install -r requirements.txt`)*

### 3. Set Up the MySQL Database
1.  Start your MySQL Server.
2.  Log in to your MySQL client (e.g., MySQL Workbench).
3.  Execute the entire `setup.sql` script provided in the project folder. This will:
    -   Create the `courier_management` database.
    -   Create the `users`, `couriers`, and `tracking_history` tables.
    -   Insert default users for each role to get you started.

**Example using MySQL Workbench:**
-   Open Workbench and connect to your server.
-   Go to `File` -> `Open SQL Script...` and select `setup.sql`.
-   Click the lightning bolt icon to execute the script.

### 4. Configure the Database Connection
This is a crucial step.
1.  Open the `database.py` file in your code editor.
2.  Locate the `create_connection` function.
3.  **IMPORTANT**: Update the `password` to match your MySQL `root` user password. You may also need to change the `user` if you are not using `root`.

```python
# Inside database.py
connection = mysql.connector.connect(
    host='localhost',
    database='courier_management',
    user='root',            # Your MySQL username
    password='your_password'  # IMPORTANT: Change this to your MySQL password
)
5. Run the Application
Once the setup is complete, run the main application file from your terminal:
code
Bash
python main.py
The application's login window should now appear.
How to Use
Launch: Run main.py as described above.
Login or Register:
Use the default credentials below to log in as an admin, employee, or client.
Alternatively, click "Register Here" to create a new client or employee account.
Navigate the Dashboard: Based on your role, you will be directed to the appropriate dashboard with access to specific functionalities.
Logout: Use the "Logout" button in the sidebar to securely return to the login screen.
Default Login Credentials
You can use these credentials (created by setup.sql) to log in for the first time:
Admin:
Username: admin
Password: admin123
Employee:
Username: employee1
Password: emp123
Client:
Username: client1
Password: client123
Project Structure
The project is organized into several modules for clarity and maintainability:
code
Code
CourierManagementSystem/
├── main.py               # Main application controller, manages all frames
├── database.py           # Handles all MySQL database connections and queries
├── login_view.py         # Contains the Login and Registration frames
├── admin_view.py         # The dashboard frame for the Admin role
├── employee_view.py      # The dashboard frame for the Employee role
├── client_view.py        # The dashboard frame for the Client role
├── setup.sql             # SQL script to initialize the database and tables
└── README.md             # This file```

---

## Contributing

Contributions are welcome! If you have suggestions for improvements or want to fix a bug, please feel free to:
1.  Fork the repository.
2.  Create a new branch (`git checkout -b feature/YourFeature`).
3.  Commit your changes (`git commit -m 'Add some feature'`).
4.  Push to the branch (`git push origin feature/YourFeature`).
5.  Open a Pull Request.

---

## License

This project is licensed under the MIT License. See the `LICENSE` file for details.