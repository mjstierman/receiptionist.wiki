# User's Guide

This guide will instruct users on the use and concepts of the application.

## General Concepts

This is Receiptionist. It keeps and tracks your receipts. You tell the Receiptionist about your receipts, and can also upload a copy of the receipt. The receipt information is stored in a local database.

## Navigation

The application is broken down into several sections:
1. Dashboard
2. Accounts
3. Addresses
4. Categories
5. Merchants
6. Receipts

### Dashboard

A static collection of textual and graphical dashboards. The Dashboard link will not appear until receipts have been added. New dashboard items can be written in Python and stored in the utils/dashboards.py file. Use SQL queries to gather the data that you want. You can see the SQL schema in the static/schema.sql file. You will need to modify the templates/dashboard.html file to import your new dashboard item.

### Accounts

Accounts allow you to attach receipts to merchants, bound by a number. This number is usually called an "Account Number." To create an account, you will first need to create a Merchant. 

### Addresses

Addresses are records of places. They are usually optional within Receiptionist. Addresses can be tied 1-to-Many to either Receipts or Merchants or both.

### Categories

Categories are useful for placing your Receipts into arbitrary groups. As they are a field in the database, they can be queried against. For example, the default dashboard has a "Top Spending Categories" metric. You are required to create and categorize receipts for this feature to function.

### Merchants

Merchants are vendors, banks, and other organizations that you transact with. A merchant is not required to create a Receipt, but it is very helpful to know to whom your money is going.

### Receipts

This is the main component of Receiptionist. Once you have created your initial accounts, address, categories, and vendors, you will be able to record your receipts.

## Usage

### Creating and Editing Accounts

Create an account by navigating to the Accounts page:

1. Leave the drop down on "New Account"
2. Name the account
3. Select a pre-existing merchant
4. Enter the last 4 digits of the account number
5. (Optional) Enter in a balance
6. Click "Update Account"

To update or change an Account, follow the same process but select the account you wish to edit from the drop down menu. Please note that this will update all receipts with the new account information. The existing information is not imported for you; you will need to re-enter all information before clicking "Update Account".

### Creating and Editing Addresses

Create an Address by navigating to the Addresses page:

1. Leave the drop down on "New Address"
2. Give the Address a name
3. (Optional) Enter Street Address 1
4. (Optional) Enter Street Address 2
5. (Optional) Enter City
6. (Optional) Enter State
7. (Optional) Enter Postal Code
8. Enter Country
9. Click "Update Address"

To update or change an account, follow the same process but select the address you wish to edit from the drop down menu.

You will note that most fields are entirely optional, giving the Address object a large degree of flexibility. There is no "fact checking" for this; addresses will not populate, the app is not location aware. The existing information is not imported for you; you will need to re-enter all information before clicking "Update Address".

Receipt images are stored as a text string in the sql database. No uploads or metadata are kept.

### Creating and Editing Categories

Create a Category by navigating to the Categories page:

1. Leave drop down "New Category"
2. Enter a category name
3. Click "Update Category"

To edit an existing Category, select the category from the drop down and give it a new name. Note this will update the category on all receipts. The existing information is not imported for you; you will need to re-enter all information before clicking "Update Category".

### Creating and Editing Merchants

Create a Merchant by navigating to the Merchants page:

1. Leave drop down "New Merchant"
2. Enter a merchant name
3. Select an existing address
4. Click "Update Merchant"

To edit an existing Merchant, select the merchant from the drop down and give it a new name. Note this will update the category on all receipts. The existing information is not imported for you; you will need to re-enter all information before clicking "Update Merchant".

### Creating and Editing Receipts

Create a Receipt by navigating to the Receipts page:

1. Leave drop down "New Receipt"
2. (Optional) Select the Merchant at which the transaction occurred
3. (Optional) Select the location where the transaction occurred (for online purchases, it makes the most sense to use your local or home address)
4. Select the Category
5. (Optional) Enter in arbitrary tags
6. (Optional) Enter in arbitrary items
7. Enter in the POSITIVE amount of the transaction in your local currency (see "Configuring Receiptionist" for how to change the currency)
8. (Optional) Select the "Income" checkbox if this receipt was income; otherwise leave blank for spending
9. Select the Account affected by the receipt
10. Select the Date and Time at which the transaction occurred
11. Select the Timezone in which the transaction took place (UTC and Americas/USA for now only)
12. (Optional) Select "Browse..." and select a receipt image
13. Click "Update Receipt"

To edit an existing Receipt, select the receipt id from the drop down and give it a new name. You can find the receipt id in the table to the right of the form. The existing information is not imported for you; you will need to re-enter all information before clicking "Update Receipt".