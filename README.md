# Oracle-Fusion-ERP-Process-Workflows
Technical documentation and process workflows for Oracle Fusion Cloud ERP, focusing on Modern Best Practices in Financials and Procurement. Created for the Oracle ACE Apprentice Product Usage milestone.

# My Technical Journey: Oracle Fusion Cloud ERP
**By Dhanalakshmi R | Oracle ACE Apprentice Milestone**

## 1. Project Overview

This repository is a personal documentation of my hands-on exploration into Oracle Fusion Cloud ERP. After being accepted as an Oracle ACE Apprentice, I wanted to bridge the gap between theoretical certification and actual system flow. Below, I have documented the core business processes I’ve analyzed, focusing on how data moves from a simple transaction to the General Ledger.

## 2. Deep Dive: The Procure-to-Pay (P2P) Flow

I spent time analyzing how a company actually spends money and tracks it. Here is the technical breakdown of the flow I practiced:

** Step 1: Requisitioning: I explored the Self-Service Procurement module to see how internal employees request goods.

** Step 2: Purchase Order (PO) Creation: I looked at how the system automatically converts approved requisitions into POs to be sent to suppliers.

** Step 3: Receiving & Inspection: I documented the importance of the "Receipt" stage—if the system doesn't show the goods arrived, the invoice shouldn't be paid.

** Step 4: The 3-Way Match: This was a key takeaway for me. I analyzed how Oracle Fusion compares the PO, the Receipt, and the Supplier Invoice to prevent payment errors.

** Step 5: Accounting Impact: I tracked how the final payment creates a "Debit" to the Expense/Asset account and a "Credit" to the Cash account in the General Ledger.

## 3. Mastering the Functional Setup Manager (FSM)

In my view, the FSM is the "heart" of any Oracle implementation. Instead of searching through random menus, I used FSM to:

** Create Implementation Projects: I learned how to "scope" a project by selecting only the modules a business needs (like Financials or Procurement).

** Manage Task Lists: I followed the logical sequence of setup tasks, such as "Manage Legal Entities" followed by "Manage Chart of Accounts".

** Export/Import Configurations: I explored how to move setup data between different environments using CSV packages.

## 4. My Personal Technical Insights

During this "Product Usage" phase, I realized three things that changed how I view ERP:

** 1.The Subledger Secret: I used to think everything went straight to the General Ledger. Now I understand that Subledger Accounting (SLA) acts as a "filter" that keeps the GL clean and organized.

** 2.Modern Best Practices (MBP): I realized that trying to change Oracle to fit an old business process is a mistake. It is much better to adopt Oracle's built-in "Best Practices" for faster implementation.

** 3.Data Integrity: I saw how the "Single Source of Truth" in the cloud prevents the classic problem of Finance and Procurement having different numbers at the end of the month.
