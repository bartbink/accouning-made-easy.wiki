Welcome to the accouning-made-easy wiki!

In the wiki the design requirements will be stipulated.

### 1. **Introduction**
- **Purpose:** The main goal is to make business accounting as simple as possible, with the highest degree of automation, so the time spent accounting is down to a minimum.
- **Scope:** The app will be a powerfull online accounting platform meeting the requirements of a country's TAX administration and financial reporting. It will interface with your bank where possible and will suggest rules to automate Journal Entries. Because most of accounting is repetitive, it should be possible to automate it.  

### 2. **User Requirements**
- **Target Audience:** The app is targeted at sole traders, freelancers, small businesses, online shops, etc.
- **User Stories:**
* Purchase Transaction (Greengrocer Example)

> - Step 1: User selects “New Purchase” and inputs supplier (wholesaler) details and item (e.g., 200 apples at €20 including 6% VAT).
> - Step 2: The app creates a Delivery Event for 200 apples and adjusts inventory stock from 150 apples to 350 apples.
> - Step 3: The app creates a Payment Event for €20 and adjusts the Money Stock (Bank Account) from €1357.75 to €1337.75.
> - Step 4: A Duality Relationship is established between the delivery event and payment event.

![image](https://github.com/user-attachments/assets/1cd78c92-d680-42fe-ba26-9d25c2e347bd)


* Tax Reservation Flow

> - Step 1: User accesses "Tax Reservations."
> - Step 2: App automatically calculates and reserves €1.20 VAT based on the latest purchase.
> - Step 3: The app transfers the €1.20 from VAT Stock to the general Money Stock.

![image](https://github.com/user-attachments/assets/af001c8e-144c-4e7c-9b16-4f9fb61983db)


### 3. **Functional Requirements**
- **Core Accounting Features:**
  - **Ledger Management:** Ability to record transactions in different accounts.
  - **Journal Entries:** Automated and manual journal entry capabilities.
  - **Bank Reconciliation:** Sync with bank accounts and manual entry for reconciliation.
  - **Invoicing:** Create, send, and track invoices.
  - **Expense Tracking:** Categorize and track expenses.
  - **Financial Reports:** Generation of balance sheets, income statements, cash flow statements, etc.
  - **Real-Time Depreciation Tracking:** Incorporate government- or market-driven asset depreciation models for dynamic asset valuation.

- **Additional Features:**
  - **Multi-currency Support:** Handling transactions in different currencies.
  - **Tax Calculation:** Automated tax calculations, checks and payment preperation based on region.
  - **Budgeting Tools:** Set and track budgets (later).
  - **Inventory Management:** Aimed at businesses with physical products.
  - **Timekeeping:** Set to track time spent on projects and clients.
  _ **Tax rules and subsedies:** Advice and implementation of incentives, changes in regulations, etc.

- **Integration:**
  - **API Access:** For third-party tool integration (e.g., payment gateways, CRM software).

### 4. **Non-Functional Requirements**
- **Performance:** Response times, load handling (e.g., how many transactions per second it can handle).
- **Security:**
  - Data encryption in transit and at rest.
  - User authentication (e.g., two-factor authentication).
  - Compliance with financial regulations per region.
- **Usability:**
  - Intuitive user interface.
  - Help sections or tutorials within the app.
- **Reliability:** Uptime requirements, error handling, and recovery methods.
- **Scalability:** Ability to scale with user growth or increased data.

### 5. **Technical Specifications**
- **Platform:** 
  - Web only, reactive to desktop, notepad and mobile.
- **Logic:** 
  - REA based graph
  - rule sets per region to ensure financial regulations are met.
  - rule sets per region to deploy in different regions.
- **Technology Stack:**
  - Backend: tripple based for easy schema additions.
  - Frontend: Web based, reactive, responcive.
  - Database type: RDF(S) SPARQL endpoint.
  - Cloud services if any (still undetermaned).

- **Architecture:**
  - Microservices
  - Use of containers (Docker, Kubernetes) to facilitate scalability.

### 6. **User Interface Design**
- **Mockups:** Basic designs to show layout and flow.
- **Design Principles:** Adherence to design standards Human Interface Guidelines.

### 7. **Testing Specifications**
- **Types of Testing:** Unit, Integration, System, Acceptance, Regression testing.
- **Test Cases:** Examples of test scenarios for critical functionalities.

### 8. **Deployment and Maintenance**
- **Deployment Plan:** How the app will be rolled out (phases, beta testing, etc.).
- **Maintenance:** Scheduled itterative updates, bug fixes, version control.

### 9. **Legal and Compliance**
- **Regulatory Compliance:** Ensure local financial regulations are met.
- **Licensing:** Any third-party libraries or tools that need licensing.

### 10. **Feedback and Iterative Improvement**
- **User Feedback Channels:** How feedback will be collected and addressed.
