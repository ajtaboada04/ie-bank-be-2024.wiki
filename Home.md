# ie-bank-be-2024 Design Document

## 1. Introduction

### Product Description:
The 'ie-bank' project is a backend service designed for banking operations like managing user accounts and handling transactions. It’s built using Flask and SQLAlchemy, and it’s set up to be scalable and reliable for a real-world banking system.

### Why we’re building this:
We’re developing this to create a secure, efficient backend that handles everyday banking needs like user account management, transactions, and account balances. The goal is to make sure it’s reliable, scalable, and secure while keeping everything simple for both users and admins.

### Key Features:
- Integration with PostgreSQL for reliable data handling.
- RESTful API that works well with a Vue.js frontend.
- Cloud-friendly with scalable infrastructure (we’re using Azure).

### What we’re aiming for:
We want to provide a solid backend that supports typical banking functions like account management. The idea is to build something secure, scalable, and easy to maintain using modern cloud services.

---

## 2. Assumptions and Constraints

### Assumptions:
1. The app will be hosted on Azure, specifically using their App Services and PostgreSQL.
2. The dev team will have access to Python 3.10+ and Flask for backend development.
3. We assume that Azure’s cloud services will provide the scalability and reliability we need.
4. Security protocols like HTTPS will always be enforced for data transmission.
5. We’ll have CI/CD pipelines running through GitHub Actions.

### Constraints:
1. **Standards:** We’re following RESTful API principles and using Azure’s infrastructure for hosting.
2. **Schedule:** We’re tied to the deadlines set by the university, so the final version needs to be ready by then.
3. **Budget:** The total monthly cost for Azure services is $154.34, which includes PostgreSQL ($24.82), App Service Plan ($109.5), and Application Insights logs ($20).
4. **Preferred Language:** Python for backend, specifically using Flask.
5. **Tools:** Flask for development, Vue.js for the frontend, and GitHub Actions for CI/CD.

---

## 3. General System Description

![image](https://github.com/user-attachments/assets/fa11e39f-726d-4260-ae7c-ba76f74860d8)


### System Overview:
Our system is made up of a few key parts:
- **Frontend:** A Vue.js app that talks to the backend via API calls to display account data and handle interactions.
- **Backend:** A Flask-based REST API that processes user requests, handles the business logic, and talks to the database.
- **Database:** PostgreSQL hosted on Azure, which stores all our data.

### How they talk to each other:
- The **frontend** communicates with the **backend** through RESTful API calls.
- The **backend** interacts with **PostgreSQL** using SQLAlchemy to perform database operations.
- GitHub Actions handles the CI/CD workflow, making sure everything gets deployed smoothly to Azure.

---

## 4. Infrastructure Architecture Design

Here’s a simple diagram to visualize the setup (include diagram).

- **Azure App Service:** Hosts the Flask API, ensuring it can scale as traffic grows.
- **Azure Database for PostgreSQL:** Stores all the important data like account details and transaction histories.
- **CI/CD Pipeline:** We’re using GitHub Actions to automatically deploy new updates to the cloud.

---

## 5. Environments Design

### Local Development:
This is where we test things out on our machines, using Flask's dev server and a local PostgreSQL instance.

### Cloud Development:
This environment is hosted on Azure for testing things in a cloud environment (basically, seeing how it performs when it’s not just on our local machines).

### UAT (User Acceptance Testing):
A separate environment on Azure where we simulate production and do final testing before release.

---

## 6. Release Strategy

1. **Local Testing:** First, we push changes to our local environment for quick testing.
2. **Cloud Development Testing:** Then, we deploy to Azure for more thorough testing.
3. **Production:** Once everything is good in the UAT, the final version goes live via our GitHub Actions pipeline.

---

## 7. Functional Requirements

1. **Create Account**  
   Users can sign up for a new bank account by entering their full name, country, and preferred currency. The system checks that the details are valid and creates the account, displaying a confirmation message. Errors will show up if any info is incorrect.

2. **Delete Account**  
   Users can delete their account by selecting the "delete" option. The system confirms the deletion, removes the account from the database, and shows a success message.

3. **Login**  
   Users can log in by entering their username and password. The system checks that the credentials are correct and displays the user's home page. If something’s wrong, the user gets an error message.

4. **Logout**  
   Users can log out by pressing the logout button. The system terminates the session and redirects the user to the homepage.

5. **Change Username/Password**  
   Users can update their username or password by entering their email and new details. The system checks the email and makes sure the new password is strong or username is available. A confirmation message shows up after changes.

6. **Notifications**  
   Users receive notifications for important actions like recent transactions or deposits via email. These alerts are triggered by specific events in the system.

7. **Two-Factor Authentication**  
   For extra security, users need to enter a verification code when logging in or making transfers. The system validates the code and allows users to proceed.

8. **Deposit Money**  
   Users can deposit money by entering the amount. The system makes sure the amount is valid, updates the balance, and sends a confirmation email.

9. **Transfer Money**  
   Users can send money to other users by entering the recipient's details and transfer amount. The system ensures the sender has enough balance and that the recipient exists. Both accounts are updated, and a confirmation message is sent.

10. **Withdraw Money**  
    Users can withdraw funds by entering the amount. The system checks if the user has enough money, updates the balance, and sends a confirmation.

11. **Set Max Transaction Limit**  
    Users can set a daily transaction limit by entering a maximum amount. The system ensures the limit is valid and applies it.

12. **View Transaction History**  
    Users can see their past transactions, including dates and descriptions. The system displays the most recent transactions first.

13. **Request Money**  
    Users can request money from another user by selecting the amount and account. Once the recipient approves, the transaction is processed.

14. **Create a Savings Account**  
    Users can open a savings account, separate from their main account. The new account will appear in their account list.

15. **View Account Details**  
    Users can view their account info, like balance and recent activity, by selecting their account.

16. **Edit Account Details**  
    Users can update their account details, like name or currency, by selecting "Edit." The system applies the changes and shows a confirmation.

17. **Export Transaction History**  
    Users can download their transaction history as a PDF by selecting a date range. The system generates a downloadable file.

18. **Set Up Automatic Payments**  
    Users can schedule recurring payments for bills, like rent or utilities. The system processes the payments on the scheduled dates and sends notifications after each one.

19. **Lock/Unlock Card**  
    Users can temporarily lock or unlock their bank card. The system updates the card status and sends a notification.

20. **Session Timeout**  
    After 30 minutes of inactivity, the system logs the user out and displays a session timeout message.

---

### Requirements Traceability Matrix (RTM)

| Requirement ID | Description                         | Input                                | Validation                         | Processing                      | Output                                    | Engineering Algorithms/Business Rules                       |
|----------------|-------------------------------------|--------------------------------------|------------------------------------|----------------------------------|------------------------------------------|------------------------------------------------------------|
| FR1            | Create Account                      | Name, Country, Currency              | Ensure all fields are filled       | Error handling for invalid data | User account is created and confirmation | Ensure user is 18+ years, generate unique account number   |
| FR2            | Delete Account                      | User selects "Delete"                | Validate account exists            | Remove account from database     | Confirmation of account deletion         | Deletion requires verification                            |
| FR3            | Login                               | Username and Password                | Ensure credentials are valid       | Validate credentials             | User logs in or error message            | Hash passwords, lock account after 3 failed attempts       |
| FR4            | Logout                              | Logout button pressed                | No validation required             | Terminate session                | User logged out, redirected to homepage  | Clear session data                                       |
| FR5            | Change Username/Password            | Email, new username & password       | Ensure valid email, strong password| Error handling for weak inputs   | Confirmation message                     | Password min. 8 characters, username uniqueness            |
| FR6            | Notifications                       | No input                             | No validation required             | Triggered by system events       | Email notification                       | Trigger based on user preferences                         |
| FR7            | Two-Factor Authentication           | Verification code                    | Ensure code is valid               | Verify user’s code               | User proceeds after verification         | Codes expire after 30 seconds                             |
| FR8            | Deposit Money                       | Deposit amount                       | Ensure amount > 0                  | Validate, update balance         | Confirmation email                       | Daily deposit limit of $5,000                             |
| FR9            | Transfer Money                      | Amount, recipient details            | Ensure valid recipient, sufficient funds| Validate recipient, update balances | Confirmation message              | Max $5,000 per day per recipient, record in both accounts  |
| FR10           | Withdraw Money                      | Withdrawal amount                    | Ensure sufficient balance          | Validate balance                 | Updated balance, confirmation email      | Alert for withdrawals over $5,000                         |
| FR11           | Set Max Transaction Limit           | Limit amount                         | Ensure limit > 0                   | Validate and apply limit         | Limit set, confirmation message          | Restrict transactions exceeding limit                     |
| FR12           | View Transaction History            | No input                             | No validation required             | Get history from database        | Display transaction history              | Fetch records based on account type, order by date         |
| FR13           | Request Money                       | Amount, requesting user's details    | Ensure valid account               | Request money, notify recipient  | Recipient receives request               | Transaction completed upon recipient approval             |
| FR14           | Create Savings Account              | Select option to create savings      | No validation required             | Create savings account           | New savings account displayed            | Savings account follows deposit/withdrawal rules          |
| FR15           | View Account Details                | Select account                       | No validation required             | Fetch details from database      | Display account details                  | Ensure real-time data accuracy                            |
| FR16           | Edit Account Details                | User inputs changes                  | Ensure fields are valid            | Update profile details           | Confirmation of changes                  | Verify user before updating                               |
| FR17           | Export Transaction History          | Select account, date range           | Validate date range                | Generate PDF                     | Downloadable transaction history         | Compress data into a PDF                                  |
| FR18           | Set Up Automatic Payments           | Account, recipient details, schedule | Ensure valid recipient and schedule| Schedule payments                | Payments processed, notification sent    | Scheduler sets recurring transactions                     |
| FR19           | Lock/Unlock Card                    | Select card                          | No validation required             | Lock/unlock card in system       | Card locked/unlocked, notification sent  | Stop transactions immediately                             |
| FR20           | Session Timeout                     | No input                             | No validation required             | End session after 30 min         | Timeout message, user logged out         | Session timeout after inactivity                          |


---

## 8. Non-Functional Requirements

### Security

#### Authentication
- **Description**: The system must implement an authentication mechanism to prevent unauthorized access to any environment.
- **Details**: Authentication of coders using Azure Active Directory, managing access permissions with Role-Based Access Control (RBAC) to control who can modify critical resources.

#### Data Encryption
- **Description**: All sensitive user data, including personal details and account information, must be encrypted.
- **Details**: Encrypt data in the SQLite database for testing, ensure secure communication between the backend and frontend via HTTPS.

#### Logging and Monitoring
- **Description**: The system must monitor and log activities to detect unauthorized access or breaches.
- **Details**: Basic logging for testing; using Azure’s Application Insights and logs for breach detection.

#### Firewalls
- **Description**: Firewalls must block unauthorized users from accessing critical backend and database data.
- **Details**: Use Azure Firewall and restrict API access to specific IP addresses.

#### Secure Remote Access (VPN)
- **Description**: Use Virtual Private Networks (VPNs) to provide secure remote access for employees.
- **Details**: VPNs encrypt internet traffic, protecting sensitive data transmitted over public networks.

### Availability and Reliability

#### System Availability
- **Description**: The system must be available 24/7.
- **Details**: Maintenance must happen outside business hours and peak times. Use Azure App Service and Azure PostgreSQL to ensure 100% uptime.

#### Recovery from Crashes
- **Description**: The system must recover within 3 minutes after a crash.
- **Details**: Utilize Azure Availability Zones for redundancy and automatic failover for Azure PostgreSQL.

#### Scheduled Downtime
- **Description**: Maintenance should not exceed 5 hours per month and must occur after peak times (1 AM-6 AM).
- **Details**: Notify users 72 hours in advance of scheduled downtime.

#### System Monitoring and Alerts
- **Description**: Real-time system monitoring must detect issues instantly.
- **Details**: Use Azure Application Insights with alerts for immediate problem detection.

#### Backup System
- **Description**: Backups must ensure no critical data loss.
- **Details**: Enable Point-in-Time Recovery (PITR) for PostgreSQL and Auto-Scaling for Azure App Service.

### Recoverability

#### Point-in-Time Recovery (PITR) for Database
- **Description**: The system must recover the database to any point in the past week in case of a crash.
- **Details**: Enable PITR for PostgreSQL with automated backups.

#### Automated Backups
- **Description**: Daily automated backups must be stored securely.
- **Details**: Backups must be available for use during failures.

#### Regular Recovery Testing
- **Description**: Regular testing should be done to ensure recovery measures work as expected.
- **Details**: Weekly recovery testing will simulate failures to ensure recovery goals are met.

#### Crash Alerts
- **Description**: The system must send immediate crash alerts for prompt attention.
- **Details**: Use Azure Monitor or Application Insights for real-time notifications.

#### Data Integrity Verification
- **Description**: After recovery, the system must ensure data integrity to prevent corruption.
- **Details**: Perform automated integrity checks post-recovery to confirm database consistency.

### Business Continuity

#### Constant Availability of Services
- **Description**: Essential services (e.g., login, account management) must remain available even during a disaster.
- **Details**: Use Azure Availability Zones for 24/7 access to critical services.

#### Disaster Recovery Plan
- **Description**: The system must have a disaster recovery plan to switch to backup servers in case of failure.
- **Details**: Use Azure Availability Zones to ensure continued service during region failures.

#### Protection of Data During Disaster
- **Description**: The system must protect important data during and after disasters.
- **Details**: Use Azure Geo-Redundant Storage for automatic data replication across regions.

#### Notifications During Disaster
- **Description**: Stakeholders and users must receive notifications during system crashes.
- **Details**: Automated emails will update everyone on the system status.

#### Regular Testing
- **Description**: Regular system testing is necessary to detect vulnerabilities.
- **Details**: Use Azure Security Center for diagnostics and performance checks.

### Cost Management

#### Cloud Cost Monitoring and Alerts
- **Description**: Real-time cost monitoring tools must track cloud resource usage and send budget alerts.
- **Details**: Use Azure Cost Management for real-time tracking and alerts.

#### Deallocation of Unused/Inactive Resources
- **Description**: Automatically deallocate unused resources to prevent unnecessary costs.
- **Details**: Use Azure Automation or AWS Auto-Scaling to manage resource allocation dynamically.

#### Using Free Plans
- **Description**: Leverage free cloud provider plans when possible to reduce costs.
- **Details**: Use Azure Free Services for non-critical tasks.

#### Monthly Spending Reports
- **Description**: Generate monthly reports to identify unnecessary spending.
- **Details**: Use Azure Cost Management to produce detailed spending reports.

#### Scaling Resources During Peak Times
- **Description**: The system must scale resources dynamically based on demand.
- **Details**: Use Azure Autoscaling to allocate and deallocate resources as needed.

### System Maintenance and Support

#### Regular Updates
- **Description**: Keep the system up-to-date with the latest technologies to enhance security and performance.
- **Details**: Use Azure's automatic patching for regular updates.

#### Customer Feedback Loop
- **Description**: Implement a feedback loop to maintain customer satisfaction and improve system quality.
- **Details**: Use feedback to implement requested features and improvements.

#### Monthly System Performance Reports
- **Description**: Generate reports on system issues and vulnerabilities.
- **Details**: Use Azure Monitor or AWS CloudWatch for performance data collection.

#### Using Version Control
- **Description**: All software changes must be documented using version control.
- **Details**: Use Git for version control to track changes and fix errors efficiently.

#### Database Maintenance
- **Description**: Regular database maintenance ensures optimal performance.
- **Details**: Use Azure SQL Database Advisor for automated database maintenance and performance improvement.

---

## 9. Software Modeling

### Use Case 1: Create a User Account

**Summary:**  
To enable users to access the system's features, they must first create an account.

**Basic Flow:**
1. The user clicks on ‘Manage Accounts’ on the home page.
2. The system navigates the user to the Account Management page.
3. The user selects the option to ‘Create Account’.
4. The system prompts for the user's Name, Currency, and Country.
5. The user inputs their name, currency, and country information.
6. The system verifies that all required fields are completed.
7. The system generates a unique account number/ID for the user.
8. The system presents the user with their Account Name, Number, Balance, Currency, Country, Status, and available Actions (Edit/Delete), along with a confirmation message stating, “Account Created Successfully!”

**Alternative Flows:**  
- In Step 4: If any fields are left blank, a message stating “please fill in this field” will appear, prompting the user to complete the required fields before proceeding.

**Extension Points:**  
None

**Preconditions:**  
The user must have access to the internet.

**Postconditions:**  
The user will have the ability to edit or delete their account details as needed.

### Use Case 2: Update User Account Name

**Summary:**  
A user is able to change their account Name.

**Basic Flow:**
1. The user goes to the home page.
2. The user clicks on ‘Manage Accounts’.
3. The system takes the user to the Account Management page.
4. The user finds their account details and selects ‘Edit’ under Actions.
5. The system prompts the user to enter the new ‘Name’.
6. The user types in their desired Name changes.
7. The system verifies that the input field is not left blank.
8. The system shows the user’s account details with the updated name and a confirmation message stating, “Account Updated Successfully”.

**Alternative Flows:**  
- In Step 6: If the user tries to update the account name but leaves the field empty, a message saying “please fill in this field” will appear, and the process will return to Step 7.

**Preconditions:**  
The user must have already created an account.

**Postconditions:**  
The user’s account information is saved with the most recent updates.

### Use Case 3: Delete User Account

**Summary:**  
A user is able to remove their existing account.

**Basic Flow:**
1. The user goes to the home page.
2. The user clicks on ‘Manage Accounts’.
3. The system redirects the user to the Account Management page.
4. The user locates their account details and selects ‘Delete’ under Actions.
5. The system proceeds to delete the account, removes it from view, and displays a message stating, “Account Deleted Successfully!”.

**Alternative Flows:**  
- None

**Preconditions:**  
The user must have previously created an account.

**Postconditions:**  
The user’s account is permanently removed from the system.

---

### Entity Relationship Diagram

For now, this is the what we have. (The accounts table). As the project progresses, we will add more tables for users and transactions.

![image](https://github.com/user-attachments/assets/ea09c6ff-c816-4da1-a72f-805049cdcac5)

### Data Flow Diagram

![image](https://github.com/user-attachments/assets/185c702b-e1f2-441a-98b9-0acee9ba0580)

---

### Software Quality Assurance (SQA) Requirements

#### Test Plan

**Testing Approach and Types of Tests:**

We’ve got a solid plan to ensure our web app runs smoothly with no major hiccups. Here’s how we’ll test everything, covering the backend, frontend, integration, and deployment:

1. **Unit Testing (Backend):**  
   - **Goal:** Check that each code unit (like API endpoints) works well on its own.  
   - **Example:** Testing methods for user management, such as creating and deleting accounts.  
   - **Tools:** Using Pytest to test Flask API endpoints.

2. **Functional Testing (Backend):**  
   - **Goal:** Ensure the whole backend process works from start to finish.  
   - **Example:** Inputting user data during account creation and confirming it’s saved in the database.  
   - **Tools:** Using Postman for API endpoint testing.

3. **Integration Testing (Frontend and Backend):**  
   - **Goal:** Make sure the frontend (Vue.js) and backend (Flask API) communicate correctly.  
   - **Example:** Testing user actions like creating, editing, and deleting accounts through the UI.  
   - **How:** 
     - Monitor API requests with Postman and browser tools.
     - Check that the backend responses (success/error messages) show up correctly on the frontend.

4. **Deployment Testing (Development Environment):**  
   - **Goal:** Verify that the app can be deployed without issues.  
   - **How:** Each section (frontend, backend, infrastructure) is deployed and tested, fixing any errors until everything runs smoothly.  
   - **Tools:** GitHub Actions for automating deployments.

5. **User Acceptance Testing (UAT):**  
   - **Goal:** Simulate real-world deployment to ensure the system meets business needs and gather feedback from stakeholders.  
   - **How:** Deploy and test all sections in the UAT environment, fixing any issues for a seamless rollout.  
   - **Tools:** GitHub Actions to automate deployments to the UAT environment.

Links to each of the tests and Results:

Unit Testing: https://github.com/ajtaboada04/ie-bank-be-2024/blob/main/tests/unit/test_model.py

Functional Testing: https://github.com/ajtaboada04/ie-bank-be-2024/tree/main/tests/functional

Deployment Testing:
* Infrastructure: https://github.com/ajtaboada04/ie-bank-infra-2024/actions
* Backend: https://github.com/ajtaboada04/ie-bank-be-2024/actions
* Frontend: https://github.com/ajtaboada04/ie-bank-fe-2024/actions

UAT Environment:
* Backend: https://ataboada-be-uat.azurewebsites.net/
* Frontend: http://ataboada-fe-uat.azurewebsites.net/

![image](https://github.com/user-attachments/assets/e8604112-c8e2-42fa-bf5a-645a8d091e3d)
