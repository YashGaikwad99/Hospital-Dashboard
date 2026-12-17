
#  Hospital Management Analytics Dashboard | Power BI

## 1. Project Title / Headline

 **Hospital Management Analytics: Interactive Healthcare Insights Dashboard**

A dynamic and interactive Power BI dashboard designed to analyze hospital operations, patient information, doctor performance, appointments, medical inventory, and financial activities. This dashboard provides meaningful insights into hospital management through data visualization, KPI tracking, and interactive reporting.

## 2. Short Description / Purpose

The Hospital Management Analytics Dashboard is an interactive Power BI reporting solution designed to monitor and analyze key hospital operations across multiple departments.

The dashboard provides insights into patient admissions and discharges, doctor performance, appointment scheduling, bed availability, patient satisfaction, medical inventory, and hospital finances.

It helps hospital administrators and management teams monitor operational performance, understand resource utilization, track financial activities, and make informed, data-driven decisions.

## 3. Tech Stack

The dashboard was developed using the following tools and technologies:

- 📊 **Power BI Desktop** – Main data visualization and dashboard development platform.
- 📂 **Power Query** – Data cleaning, transformation, and preparation.
- 🧠 **DAX (Data Analysis Expressions)** – Used to create calculated measures, KPIs, financial calculations, patient statistics, and dynamic reporting.
- 🗄️ **Data Modeling** – Structured data tables and relationships for analyzing patients, doctors, appointments, hospital beds, medicines, and financial records.
- 📈 **Interactive Visualizations** – Cards, bar charts, column charts, line charts, donut charts, gauges, tables, and slicers.
- 📁 **File Formats** – `.pbit` (Power BI Template) and `.pbix` (Power BI Project).

## 4. Data Source

**Source:** Hospital Management Dataset (included in the Power BI data model).

The dashboard contains multiple datasets covering different aspects of hospital operations, including:

- **Patient Information:** Patient ID, name, gender, age, blood group, admission date, discharge date, and patient status.
- **Doctor Information:** Doctor name, specialization, department, salary, experience, qualification, and availability.
- **Appointments:** Appointment ID, patient ID, doctor ID, appointment date, appointment time, status, and consultation fees.
- **Medical Inventory:** Medicine names, categories, suppliers, stock quantities, unit prices, and expiry dates.
- **Hospital Beds:** Bed ID, room ID, occupancy status, and patient allocation.
- **Billing Information:** Bill ID, payment status, payment method, charge type, and billing amount.
- **Staff Information:** Staff ID, department, role, salary, and joining date.
- **Patient Tests:** Test ID, patient ID, test status, results, dates, and payment information.

These datasets provide a foundation for analyzing hospital operations, healthcare resources, and financial performance.

## 5. Features / Highlights

### • Business Problem

Hospitals manage large amounts of information related to patients, doctors, appointments, medical inventory, hospital beds, and financial transactions.

Without an integrated reporting system, hospital administrators may find it difficult to monitor patient activity, manage available resources, evaluate doctor performance, and track financial operations.

Important questions include:

- How many patients are registered in the hospital?
- What is the distribution of admitted and discharged patients?
- How efficiently are hospital beds being utilized?
- Which doctors are managing patients?
- How satisfied are patients with hospital services?
- What are the hospital's total billing amounts and medical inventory levels?

### • Goal of the Dashboard

The primary goal is to develop an interactive hospital analytics dashboard that:

- Monitors patient admissions and discharges.
- Tracks appointments and doctor performance.
- Analyzes hospital bed and room utilization.
- Measures patient satisfaction.
- Monitors medical stock and medicine sales.
- Tracks hospital billing and financial performance.
- Supports better operational and resource-management decisions.

### • Walkthrough of Key Visuals

**1. Home Dashboard**
- Main navigation page for accessing different hospital report sections.
- Provides an organized entry point to the dashboard.

**2. Hospital Overview Dashboard**
- Patient Count: Displays the total distinct number of patients.
- Discharged Patients: Tracks the number of discharged patients.
- Discharge Percentage: Measures the proportion of discharged patients.
- Patient Satisfaction: Displays patient satisfaction ratings.
- Patient Status Analysis: Compares patient admission statuses.
- Bed Status: Visualizes hospital bed occupancy information.
- Financial Charges: Displays billing amounts by charge type.
- Patient Trends: Shows patient count trends over time.

**3. Patient Dashboard**
- Patient Information: Provides patient-related details.
- Patient Filtering: Allows users to explore individual patient records.
- Medicine Sales: Tracks the quantity of medicines sold.
- Patient Satisfaction: Monitors patient feedback and ratings.
- Billing Analysis: Provides insights into patient billing information.
- Financial Summary: Displays relevant patient-related financial metrics.

**4. Doctor Dashboard**
- Doctor Selection: Allows filtering and analyzing individual doctors.
- Doctor Fees: Tracks consultation and doctor-related fees.
- Doctor Commission: Calculates estimated doctor commissions.
- Commission Rate: Supports interactive commission-rate analysis.
- Performance Target: Uses a gauge visual to monitor performance against a target.
- Patient Details: Displays patient information associated with doctors.
- Financial Analysis: Provides insights into doctor-related financial performance.

**5. Hospital Dashboard**
- Age Group Analysis: Displays patient distribution by age category.
- Patient Satisfaction: Highlights patient satisfaction ratings.
- Patient Details: Displays patient names, IDs, and appointment notes.
- Doctor Information: Shows doctor and associated patient information.
- Room Analysis: Compares room types and bed statuses.
- Surgery Scheduling: Provides surgery appointment date filtering.

**6. Finance Dashboard**
- Total Bill Amount: Tracks hospital billing performance.
- Patient Count: Displays the number of patients.
- Medicine Stock: Monitors available medicine quantities.
- Medicine Sales: Tracks medicine sales quantities.
- Staff Analysis: Displays staff-related information.
- Doctor Fees: Analyzes doctor-related fees.
- Supplier Stock Analysis: Compares inventory quantities by supplier.
- Monthly Medicine Sales: Shows medicine sales trends over time.
- Charge Type Analysis: Compares different hospital billing categories.

### • DAX Measures and Calculations

Several DAX measures were implemented to support dynamic analysis:

- **Patient Count:** DISTINCTCOUNT of patient IDs.
- **Total Bill Amount:** Calculates total billing after deducting discounts.
- **Discharged Patients:** Calculates the number of discharged patients.
- **Discharge Percentage:** Calculates the percentage of discharged patients.
- **Total Medicine Stock:** Calculates available medicine quantities.
- **Total Medicine Sales:** Calculates the total quantity of medicines sold.
- **Doctor Commission:** Calculates commission using the commission rate.
- **Patient Satisfaction:** Calculates and displays satisfaction ratings.

### • Business Impact & Insights

**Operational Efficiency:** Helps hospital administrators monitor patient activity, appointments, and hospital resources.

**Patient Management:** Provides insights into patient admissions, discharges, and satisfaction.

**Doctor Performance:** Supports the analysis of doctor-related fees, commissions, and patient information.

**Inventory Management:** Helps monitor medicine stock quantities, suppliers, and medicine sales.

**Financial Management:** Provides insights into hospital billing, charges, discounts, and doctor fees.

**Resource Optimization:** Helps management understand bed occupancy and room utilization.

**Data-Driven Decisions:** Converts hospital operational data into meaningful visual insights to support better management decisions.
