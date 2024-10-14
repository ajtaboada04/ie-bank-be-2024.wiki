# ie-bank-be-2024 Design Document

## Overview

IE Bank is an online platform designed to facilitate bank account management, prioritizing user-friendly interactions and efficient data processing. The IT team has been assigned the responsibility of upgrading the existing system by introducing new functionalities, enhancing testing coverage, and refining the development workflow. These improvements aim to resolve the current system’s limitations while preparing it for future scalability and regulatory compliance.

### Reasons for System Upgrades:

- The web application currently lacks a home page.
- There is no functionality to capture and submit a 'country' field during the bank account creation process.
- The backend API is lacking sufficient unit and functional tests.
- There is no established branch-based workflow for ensuring code integrity and collaboration.
- Monitoring features for tracking performance and errors are absent.
- There is no dedicated User Acceptance Testing (UAT) environment available for pre-production evaluations.

### Planned Key Features:

1. **Home Page Development**:  
   A home page will be implemented to act as a central entry point, enhancing navigation and providing direct links to other areas of the application.

2. **Inclusion of Country Field in Account Creation**:  
   The system will allow users to input a 'country' field when creating bank accounts, enabling them to save and submit this information effectively.

3. **Comprehensive Unit and Functional Testing**:  
   The backend API will be fortified with extensive unit and functional tests to ensure reliable operations and validate all HTTP methods, guaranteeing that both new and existing functionalities are adequately tested.

4. **Adoption of GitHub Flow for Branch Management**:  
   A GitHub Flow approach will be instituted to create a branch-based workflow, mandating that code undergoes review and testing before being merged into the main branch. This will foster collaboration, minimize errors, and uphold code quality.

5. **Application Performance Monitoring with Azure Application Insights**:  
   The integration of Azure Application Insights will facilitate monitoring of application performance and error tracking, which will enable quicker issue resolution and optimization of the system.

6. **Establishment of a UAT Environment**:  
   A separate UAT environment will be set up, allowing business analysts to test the application under realistic conditions before it goes live.

These updates will enhance the functionality and reliability of the IE Bank account management system, ensuring it meets both current and future demands while delivering an improved user experience and more efficient development process.

## Assumptions and Constraints

### Assumptions

- **Stability of Current Infrastructure**:  
  It is assumed that the existing infrastructure at IE Bank Corp., particularly the current bank account management system, will remain stable and operational throughout the development phase. Significant issues with the existing codebase may hinder progress and require additional time for resolution.

- **Compatibility of Platforms**:  
  The project assumes that the hardware and software platforms used for both development and deployment (such as Azure services, GitHub, and the development environment) will remain compatible and accessible. Any changes in technology or updates may affect the development timeline.

- **Availability of Personnel**:  
  The project assumes that essential developers, business analysts, and IT personnel will be available throughout the project duration and possess the necessary technical skills to develop, test, and deploy the system effectively.

- **Access to Required Equipment**:  
  It is assumed that all specific equipment, such as testing environments, development machines, and monitoring tools (e.g., Azure Application Insights), will be accessible when needed. Delays in obtaining these resources could affect project progress.

- **Financial Resources for Cloud Services**:  
  The project assumes that IE Bank Corp. has adequate financial resources to sustain the Azure subscription required for deploying, testing, and monitoring the web application in various environments, including UAT and production stages.

- **Dependability of Third-Party Libraries**:  
  It is assumed that third-party libraries and packages utilized (like Flask, SQLAlchemy, and Azure Bicep) will continue to be supported and regularly updated. Significant compatibility issues could impact both development and deployment schedules.

### Constraints

The design and development of the IE Bank account management system face several constraints:

- **Technological Framework**:  
  The front end must continue to utilize Vue.js for consistency, while Flask (Python) will be employed for the back end. This limits flexibility in adopting alternative technologies and necessitates developer proficiency in these tools. Additionally, while SQLite is designated for local development and testing, PostgreSQL is required for the production environment.

- **Version Control and Deployment Protocols**:  
  GitHub is mandated for version control, and all code must reside there. Moreover, GitHub Actions will be utilized for managing CI/CD pipelines, automating deployments to development and UAT environments, thus constraining the team to specific workflows.

- **Infrastructure and Budget Limitations**:  
  The deployment must leverage Azure resources, specifically a PostgreSQL Flexible server and App Service Plan with limited hardware specifications (e.g., 1 vCore, 2 GiB memory for the database). Budget constraints necessitate cost-effective infrastructure, which may influence performance and scalability, particularly in testing scenarios.

- **Project Timeline**:  
  The project is bound by a strict deadline of October 14th, 2024, creating a tight schedule for development, testing, and deployment, allowing little room for errors or delays.

- **Compliance and Security Standards**:  
  The application must adhere to banking regulations and data privacy laws, including GDPR. Security requirements for managing sensitive customer data are stringent, necessitating the incorporation of encryption and secure authentication throughout the system.

- **Risks Related to Dependency**:  
  Reliance on third-party libraries and services (such as Flask and Azure) introduces potential risks, especially if updates or compatibility issues arise. This reliance may limit the ability to innovate or adapt quickly without affecting the stability of the system.

---

## System Overview

### Context of the System

The IE Bank Account Management System is built to enable effective management of bank accounts through a user-friendly web interface. The architecture consists of three primary components: the frontend (IE Bank Website), the backend (IE Bank API), and the database (IE Bank Database), all hosted on Azure.

- **Frontend (IE Bank Website - Azure App Service)**:  
  The frontend functions as the customer interface, delivering a cohesive experience for users to manage their bank accounts. It allows customers to perform tasks such as viewing account information, opening new accounts, and submitting updates via a user-friendly application developed with Vue.js. This component interacts with the backend through RESTful API calls, facilitating data exchange as required.

- **Backend (IE Bank API - Azure App Service)**:  
  Serving as the intermediary, the backend processes requests originating from the frontend. Whenever a user initiates an action (like creating an account or modifying information), the backend captures the corresponding HTTP request, processes the necessary data, and communicates with the database via the API. It manages business logic, data validation, and manipulation, ensuring that all operations are executed accurately and securely.

- **Database (IE Bank Database - Azure Database for PostgreSQL)**:  
  The database functions as the information repository, storing all data pertinent to accounts, including user profiles, account specifics, and transaction histories. As users interact with the frontend, the backend makes updates to the database accordingly. The database schema is structured to promote efficient data retrieval and manipulation, enabling users to access their information promptly.

The components interact following the Model-View-Controller (MVC) architectural pattern. The frontend (view) issues requests to the backend (controller), which then processes these requests and updates the database (model) as necessary. After the database has been modified, the controller sends updated responses back to the frontend, refreshing the view to display the most recent information. This synchronized interaction ensures a seamless and efficient experience for users of the IE Bank Account Management System.

---

## Infrastructure Architecture Design

Here’s a simple diagram to visualize the setup.
![image](https://github.com/user-attachments/assets/5c1fe538-a8ac-4944-904e-788f5ffd92a6)

---
## Environment Design 

The proposed system will utilize multiple environments to support various development and testing phases: a local development environment, a cloud development environment, and a user acceptance testing (UAT) environment.

- **Local Development Environment**:  
  This is where developers create and test features before merging them into the main codebase. It includes essential tools like Git for version control, Node.js for the frontend, and Python with Flask for the backend. Developers run instances of both the frontend and backend locally, using SQLite for quick database access. This setup allows for rapid feature development and isolated testing, ensuring changes don’t impact the overall application until ready for deployment.

- **Cloud Development Environment**:  
  This environment supports continuous integration and testing. The application is deployed to Azure App Services, with a PostgreSQL database hosted on Azure. It automatically updates with every code push, enabling real-time testing and validation of features, ensuring that all components work together seamlessly before moving to UAT.

- **UAT Environment**:  
  This environment allows end users to validate that the application meets their needs. It mirrors the production setup, utilizing the same Azure App Services and PostgreSQL database. Deployments occur only after merging pull requests into the main branch, ensuring thorough testing and stability. User acceptance testing is crucial for gathering feedback and ensuring alignment with business requirements.

Both the cloud development and UAT environments automate application deployment through GitHub Actions, streamlining workflows that encompass building the application and running tests at each stage. This automation helps maintain efficiency and quality control throughout the software development lifecycle.

---

## 6. Release Strategy

1. **Local Testing:** First, we push changes to our local environment for quick testing.
2. **Cloud Development Testing:** Then, we deploy to an Azure development environment.
3. **UAT** We deploy our final version to the UAT environment.

---

1. **Create Account**  
   Users can create a new bank account by entering their name, currency, and country. All fields must be validated for correctness.

2. **Retrieve All Accounts**  
   The frontend retrieves and displays a list of all bank accounts with details like account number, status, and country via a GET request to `/accounts`.

3. **Retrieve Account by ID**  
   Users can view a specific account's details using a GET request to `/accounts/<id>`, returning account details or an error if not found.

4. **Account Balance Inquiry**  
   Users can check their account balance through a dedicated interface that fetches the balance from the database.

5. **Check Account Status**  
   The current status (active/inactive) of user accounts is displayed prominently on the webpage.

6. **Change Account Name**  
   Users can update an account name using a PUT request to `/accounts/<id>`, ensuring the new name is not empty.

7. **Delete Account**  
   Users can delete an account via a DELETE request to `/accounts/<id>`, with confirmation and returned details of the deleted account.

8. **Check Currency Support**  
   Users can view supported currencies for each account type, retrieved from the database during account queries.

9. **Outputs for Frontend**  
   Newly created or updated accounts appear immediately on the webpage for real-time feedback.

10. **Outputs for Backend**  
    GET requests respond with a JSON object listing all accounts and their details in a defined format.

11. **Outputs for Database**  
    The database must accurately store account details, reflecting all CRUD operations.

12. **Unit Testing on Backend**  
    Backend functionality must be tested using pytest to ensure each function operates correctly.

13. **Functional Testing on Backend**  
    API routes must be tested for correctness and expected results via frontend or testing tools.

14. **Automated Building and Testing for Backend**  
    The backend should undergo automated testing with each build; failed tests halt deployment.

15. **Automated Building for Frontend**  
    The frontend must be built and tested to ensure no errors exist before deployment.

16. **Automated Provisioning of Resources in Azure**  
    Necessary Azure resources must be provisioned automatically using Infrastructure as Code (IaC) upon deployment.

17. **Automatic Deployment to Development Environment**  
    The development environment is deployed automatically with each code push for continuous integration.

18. **Automatic Deployment to UAT Environment**  
    The UAT environment is deployed when a pull request is made to merge into the main branch.

19. **Branch Protection**  
    The main branch implements protection rules, requiring pull requests for merges to enforce quality standards.


---

### Requirements Traceability Matrix (RTM)


---| Requirement ID | Requirement Description                                            | Input/Output        | Endpoint                    | Method      |
|----------------|------------------------------------------------------------------|----------------------|-----------------------------|-------------|
| FR-1           | Users can create a new bank account with name, currency, country | Input                | `/accounts`                 | POST        |
| FR-2           | Retrieve and display a list of all bank accounts                 | Output               | `/accounts`                 | GET         |
| FR-3           | View a specific account's details using its ID                   | Output               | `/accounts/<id>`            | GET         |
| FR-4           | Check account balance                                             | Output               | `/accounts/<id>/balance`    | GET         |
| FR-5           | Display the current status (active/inactive) of user accounts     | Output               | `/accounts`                 | GET         |
| FR-6           | Users can update an account name                                  | Input                | `/accounts/<id>`            | PUT         |
| FR-7           | Users can delete an account                                       | Output               | `/accounts/<id>`            | DELETE      |
| FR-8           | View supported currencies for each account type                  | Output               | `/currencies`               | GET         |
| FR-9           | Newly created or updated accounts appear immediately               | Output               | N/A                         | N/A         |
| FR-10          | GET requests respond with JSON object listing all accounts       | Output               | `/accounts`                 | GET         |
| FR-11          | The database accurately stores account details                    | Input/Output         | N/A                         | N/A         |
| FR-12          | Backend functionality must be tested using pytest                 | Input/Output         | N/A                         | N/A         |
| FR-13          | API routes must be tested for correctness                        | Input/Output         | N/A                         | N/A         |
| FR-14          | Automated testing with each build must halt deployment on failure | Input/Output         | N/A                         | N/A         |
| FR-15          | The frontend must be built and tested before deployment           | Input/Output         | N/A                         | N/A         |
| FR-16          | Necessary Azure resources must be provisioned automatically        | Input/Output         | N/A                         | N/A         |
| FR-17          | Development environment deployed automatically with each code push | Input/Output         | N/A                         | N/A         |
| FR-18          | UAT environment deployed on pull request merge                     | Input/Output         | N/A                         | N/A         |
| FR-19          | Main branch implements protection rules for quality standards     | Input/Output         | N/A                         | N/A         |


# Non-functional Requirements

## Security

1. **HTTPS Enforcement**  
   All communications must use HTTPS, with Azure App Service enforcing SSL for secure data transmission.

2. **User Authentication and Authorization**  
   Integration with Azure Active Directory (Azure AD) is required for managing user authentication and role-based access control.

3. **Secure Storage of Sensitive Information**  
   Sensitive data like connection strings and API keys must be securely stored using Azure Environment Variables.

4. **Application Security Features**  
   Azure App Service must have security features enabled, including a Web Application Firewall (WAF).

5. **IP Address Whitelisting**  
   Access to Azure Database for PostgreSQL must be restricted to specified IP addresses through firewall rules.

## Availability and Reliability

1. **Uptime Commitment**  
   Ensure a minimum uptime of 99.9% monthly in accordance with Azure SLAs.

2. **Scheduled Maintenance Windows**  
   Maintenance occurs during off-peak hours (12 AM - 4 AM local time), with users notified 48 hours in advance.

3. **Automatic Failover Mechanism**  
   Implement a mechanism for automatic failover to a secondary database instance upon primary failure.

4. **Regular Backups and Data Recovery**  
   Daily backups of application data must be performed for integrity and quick recovery in case of data loss.

5. **Monitoring and Incident Response**  
   A comprehensive monitoring system must track performance metrics, with an incident response plan in place.

## Recoverability

1. **Disaster Recovery Plan**  
   Develop and document a plan for restoring application services after a catastrophic event, including roles and responsibilities.

2. **Regular Backup Schedule**  
   Implement a schedule for daily full backups and hourly incremental backups, stored securely in multiple locations.

3. **Testing of Recovery Procedures**  
   Test recovery procedures twice a year through simulated disaster recovery exercises.

4. **Recovery Time Objectives (RTO) and Recovery Point Objectives (RPO)**  
   Define RTO (≤ 4 hours) and RPO (≤ 1 hour) for critical components.

5. **Automated Recovery Processes**  
   Incorporate automation for restoring services and data post-failure.

## Business Continuity

1. **Business Impact Analysis (BIA)**  
   Conduct an annual BIA to assess the impact of disruptions on critical functions and prioritize recovery strategies.

2. **Continuity Training and Awareness Programs**  
   Provide annual training for employees on business continuity procedures, including disaster simulations.

3. **Alternative Communication Channels**  
   Establish backup communication channels for internal and external communications during disasters.

4. **Emergency Response Plan**  
   Develop a detailed emergency response plan covering various disaster scenarios, including contact information and service continuity.

5. **Regular Review and Testing of Business Continuity Plans**  
   Conduct semi-annual reviews and tests of business continuity plans to assess effectiveness and make necessary improvements.

## Cost Management

1. **Budget Planning and Forecasting**  
   Establish a budget planning process for cloud resources, reviewed quarterly for adjustments based on actual usage.

2. **Cost Monitoring and Reporting**  
   Implement real-time cost monitoring with Azure Cost Management tools, generating monthly reports on resource consumption.

3. **Resource Optimization**  
   Adopt practices for optimizing resource usage, including alerts for usage and regular reviews.

4. **Cost Allocation and Chargeback Model**  
   Establish a clear model for attributing cloud costs to specific projects or teams, promoting accountability.

5. **Cloud Cost Management Policies**  
   Develop policies for resource provisioning and usage to ensure alignment with business objectives.

## System Maintenance and Support

1. **Automated Monitoring and Alerts**  
   Implement monitoring tools to track application performance, with alerts for critical issues.

2. **Comprehensive Logging and Analytics**  
   Utilize Azure Log Analytics to collect and analyze logs for system behavior insights.

3. **User Support and Issue Resolution**  
   Establish a dedicated user support process with multiple channels for issue reporting.

4. **Regular System Updates and Maintenance Windows**  
   Define a schedule for regular updates, communicated in advance to users.

5. **Documentation and Knowledge Base**  
   Maintain up-to-date documentation for troubleshooting and common issues, accessible to the support team and users.

---

## Software Modeling

### Use Case and Sequential Model

#### Use Case 1: Create Account

**Sequential Model**:
1. User selects "Create Account" option.
2. User enters required information (Name, Country, Currency).
3. User submits the form.
4. System validates the input.
   - If validation fails:
     - Display error message.
     - Prompt user to correct the information.
   - If validation succeeds:
     - System generates a new account.
     - Store account details in the database.
5. System sends confirmation to the user with account details.

---

#### Use Case 2: Edit Account

**Sequential Model**:
1. User selects the "Edit" button for the desired account.
2. System presents editable fields for Account Name and Country.
3. User makes necessary changes.
4. User submits the changes.
5. System validates the new information.
   - If validation fails:
     - Display error message.
     - Prompt user to correct the information.
   - If validation succeeds:
     - Update account details in the database.
6. System confirms the update to the user.

---

#### Use Case 3: Delete Account

**Sequential Model**:
1. User clicks the "Delete Account" button.
2. System prompts the user for confirmation.
3. User confirms the deletion.
4. System removes the account from the database.
5. System notifies the user that the account has been successfully deleted.


---

### Entity Relationship Diagram

For now, this is the what we have. (The accounts table). As the project progresses, we will add more tables for users and transactions.

![image](https://github.com/user-attachments/assets/ea09c6ff-c816-4da1-a72f-805049cdcac5)

### Data Flow Diagram

![image](https://github.com/user-attachments/assets/4c04b26b-1177-417a-bb82-d7826852b5a1)


---

### Test Plan

#### Testing Approach
Our testing approach for the IE Bank Account Management System consists of multiple layers designed to ensure thorough validation of the application’s functionality, performance, and integrity.

- **Unit Testing:** Individual components of the system, particularly the `Account` model, are tested in isolation using **pytest**. This approach ensures that each part of the codebase functions as expected before they are integrated.

- **Functional Testing:** Automated tests are implemented to verify the correct operation of API endpoints. These tests cover core functionalities such as creating, updating, retrieving, and deleting accounts.

- **Integration Testing:** This phase focuses on the interactions between different system components, such as the connection between the API and the underlying database, ensuring that they work seamlessly together.

- **User Acceptance Testing (UAT):** Real users will test the application in a simulated production environment to validate usability and functionality, ensuring that the system meets their needs and expectations.

**Major Testing Activities:**
- Developing and maintaining comprehensive automated test suites.
- Continuous integration testing triggered with each code push.
- Conducting regular manual testing sessions to capture edge cases.
- Performing periodic security and performance tests to ensure robustness.

**Testing Tools:**
- **pytest** for unit and functional testing.
- **GitHub Actions** for continuous integration and automation of test execution.
- **Bruno** for API testing and documentation.

#### Tests to be Performed
Our test suite encompasses several categories of tests:

Here's the content formatted in Markdown:

```markdown
##### Functional Tests

```python
from iebank_api import app
import pytest

def test_get_accounts(testing_client):
    """
    GIVEN a Flask application
    WHEN the '/accounts' page is requested (GET)
    THEN check the response is valid
    """
    response = testing_client.get('/accounts')
    assert response.status_code == 200

def test_dummy_wrong_path():
    """
    GIVEN a Flask application
    WHEN the '/wrong_path' page is requested (GET)
    THEN check the response is valid
    """
    with app.test_client() as client:
        response = client.get('/wrong_path')
        assert response.status_code == 404

def test_create_account(testing_client):
    """
    GIVEN a Flask application
    WHEN the '/accounts' page is posted to (POST)
    THEN check the response is valid
    """
    response = testing_client.post('/accounts', json={'name': 'John Doe', 'currency': '€', 'country': 'Spain'})
    assert response.status_code == 200

def test_delete_account(testing_client):
    """
    GIVEN a Flask application
    WHEN the '/accounts/<id>' page is requested (DELETE)
    THEN check the response is valid
    """
    response = testing_client.delete('/accounts/1')
    assert response.status_code == 200

def test_update_account(testing_client):
    """
    GIVEN a Flask application
    WHEN the '/accounts/<id>' page is updated (PUT)
    THEN check the response is valid
    """
    response = testing_client.put('/accounts/1', json={'name': 'Jane Doe', 'currency': '£'})
    assert response.status_code == 200
```

##### Unit Tests

```python
from iebank_api.models import Account
import pytest

def test_create_account():
    """
    GIVEN a Account model
    WHEN a new Account is created
    THEN check the name, account_number, balance, currency, status, and country fields are defined correctly
    """
    account = Account('John Doe', '€', country='ESP')
    assert account.name == 'John Doe'
    assert account.currency == '€'
    assert account.account_number is not None
    assert account.balance == 0.0
    assert account.status == 'Active'
    assert account.country == 'ESP'
```

Links to each of the tests and Results:

**Unit Testing**: [Unit Test](https://github.com/ajtaboada04/ie-bank-be-2024/blob/main/tests/unit/test_model.py)

**Functional Testing**: [Functional Tests](https://github.com/ajtaboada04/ie-bank-be-2024/tree/main/tests/functional)

**Deployment Testing**:
- **Infrastructure**: [Infrastructure Actions](https://github.com/ajtaboada04/ie-bank-infra-2024/actions)
- **Backend**: [Backend Actions](https://github.com/ajtaboada04/ie-bank-be-2024/actions)
- **Frontend**: [Frontend Actions](https://github.com/ajtaboada04/ie-bank-fe-2024/actions)

**UAT Environment**:
- **Backend**: [Backend UAT](https://ataboada-be-uat.azurewebsites.net/)
- **Frontend**: [Frontend UAT](http://ataboada-fe-uat.azurewebsites.net/)

![image](https://github.com/user-attachments/assets/e8604112-c8e2-42fa-bf5a-645a8d091e3d)
``` 

