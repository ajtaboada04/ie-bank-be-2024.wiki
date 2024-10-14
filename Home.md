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

### Security:
1. Data encryption (both in transit and at rest) is a must.
2. Admin access will be protected by multi-factor authentication (MFA).
3. HTTPS will be required for all API endpoints.
4. Regular vulnerability scans and security audits.
5. Role-based access control will be enforced.

### Availability & Reliability:
1. 99.9% uptime is the goal.
2. Maintenance will be scheduled during the lowest traffic times.
3. The system needs to handle a high volume of users without lag.
4. Database failover mechanisms will be in place to ensure data integrity.
5. The system will auto-scale when there’s a traffic spike.

---

