
## Library Management System - Visual Guide

### Introduction

Visual guide for The Library Management System (LMS) application. This guide offers a step-by-step walkthrough accompanied by screenshots, illustrating the flow and functionalities of the application.

### Home Page

The Home Page serves as the entry point to the LMS. To access the administrative features:

1. Click on the **Admin** button located at the top-right corner.
2. This action will direct you to the **Login Page**.

![Home Page](https://github.com/aimanlahmamsi/screenshots/blob/master/LMS_Screenshots/1-home_page.png)

### Login Page

Upon clicking the Admin button, users are redirected to the Login Page. Here, users can authenticate themselves to access the dashboard.

![Login Page](https://github.com/aimanlahmamsi/screenshots/blob/master/LMS_Screenshots/2-%20login_page.png)

### Dashboard

Successful login leads to the Dashboard, offering a comprehensive view of the application's features:

 - The top-right corner displays a dropdown menu based on user roles:
  - For users with an **Admin** role:
    - The dropdown shows sections for **Account**, **Users**, and **Logout**.
  - For users with a **Librarian** role:
    - The dropdown shows sections for **Account** and **Logout**.

![Dropdown for Admin](https://github.com/aimanlahmamsi/screenshots/blob/master/LMS_Screenshots/33-admin_Dropdown.png)    

![Dropdown for Admin](https://github.com/aimanlahmamsi/screenshots/blob/master/LMS_Screenshots/34-librarian_Dropdown.png)


- The off-canvas sidebar becomes available post-authentication providing easy navigation to various sections:
  - **Books:** Manages book-related operations.
  - **Borrowers:** Manages borrower-related functionalities.
  - **Reports:** Accesses transactional reports.

![Dashboard & Off-canvas](https://github.com/aimanlahmamsi/screenshots/blob/master/LMS_Screenshots/4-dashboard2%20.png)


### Account Section

Under the **Account** section, users can view their information and perform updates:

- Users can access and update their information, including password changes.

![Account Page](https://github.com/aimanlahmamsi/screenshots/blob/master/LMS_Screenshots/35-user_Info.png)

![Account Page](https://github.com/aimanlahmamsi/screenshots/blob/master/LMS_Screenshots/36-user_Edit_Info.png)

![Account Page](https://github.com/aimanlahmamsi/screenshots/blob/master/LMS_Screenshots/38-password_change.png)


### Users Section (Admin Only)

For users with an **Admin** role, the **Users** section displays all users with the ability to update their roles or delete them:

- Admins can manage user roles and perform necessary actions.

![Users Page - Admin Only](https://github.com/aimanlahmamsi/screenshots/blob/master/LMS_Screenshots/39-users_list.png)

![Users Page - Admin Only](https://github.com/aimanlahmamsi/screenshots/blob/master/LMS_Screenshots/40-edit_user_roles.png)

![Users Page - Admin Only](https://github.com/aimanlahmamsi/screenshots/blob/master/LMS_Screenshots/41-success_editing.png)


### Logout Section

The **Logout** section allows users to log out from the application:

- Clicking **Logout** will log the user out and redirect them to the Login Page.


### Books Section

Under the **Books** dropdown, users can access various functionalities:

#### Book Issue (Check-out)

Facilitate the process of borrowing books, users can check out books using this functionality.

![Book Issue](https://github.com/aimanlahmamsi/screenshots/blob/master/LMS_Screenshots/5-book_Issue1.png)

![Book Issue](https://github.com/aimanlahmamsi/screenshots/blob/master/LMS_Screenshots/7-book_Issue3.png)

![Book Issue](https://github.com/aimanlahmamsi/screenshots/blob/master/LMS_Screenshots/9-book_Issue5.png)

-Users are redirected to the Dashboard with the option of viewing and printing the receipt.

![Book Issue receipt](https://github.com/aimanlahmamsi/screenshots/blob/master/LMS_Screenshots/10-book_Issue_redirect_to_dashboard.png)

#### Book Return

Book return manages the check-in process for returning books to the library.

-Users can access every transaction by the **Transaction Number** (can be found on the receipt) or the **Borrower number** and the **Book ISBN**.

![Book Return](https://github.com/aimanlahmamsi/screenshots/blob/master/LMS_Screenshots/12-book_Return2.png)

![Book Return](https://github.com/aimanlahmamsi/screenshots/blob/master/LMS_Screenshots/11-book_Return1.png)

![Book Return](https://github.com/aimanlahmamsi/screenshots/blob/master/LMS_Screenshots/13-book_Return3.png)

![Book Return](https://github.com/aimanlahmamsi/screenshots/blob/master/LMS_Screenshots/14-book_Return4.png)

-Users are redirected to the Dashboard with the option of viewing and printing the receipt.

![Book Return](https://github.com/aimanlahmamsi/screenshots/blob/master/LMS_Screenshots/15-book_Return_Redirect_To_Dashboard.png)


#### Book Lookup

The Book Lookup page displays existing books and offers search functionality based on title, author, or book ISBN:

![Book Lookup](https://github.com/aimanlahmamsi/screenshots/blob/master/LMS_Screenshots/16-book_look-up1.png)

-Users can search using keywords related to the title, author, or ISBN to find specific books.

![Book Lookup By Author](https://github.com/aimanlahmamsi/screenshots/blob/master/LMS_Screenshots/18-book_look-up2.png)

![Book Lookup By Title](https://github.com/aimanlahmamsi/screenshots/blob/master/LMS_Screenshots/19-book_look-up3.png)

![Book Lookup By ISBN](https://github.com/aimanlahmamsi/screenshots/blob/master/LMS_Screenshots/20-book_look-up4.png)

-Clicking on a book redirects users to the Book Info page.

![Book Book Info](https://github.com/aimanlahmamsi/screenshots/blob/master/LMS_Screenshots/21-view_Book_Info.png)

![Book Book Info](https://github.com/aimanlahmamsi/screenshots/blob/master/LMS_Screenshots/22-edit_Book_Info.png)


#### New Book
Users can use this page to add a new book and can add other non-existed genres.

![New Book](https://github.com/aimanlahmamsi/screenshots/blob/master/LMS_Screenshots/23-add_New_Book.png)

### Borrowers Section

Under the **Borrowers** dropdown, users can perform the following actions:

#### Borrower Lookup
The Borrower Lookup page displays all borrowers and facilitates searching using keywords (email, phone number, or last four digits of the phone number):

-Users can search for specific borrowers based on keywords.
![Borrower Lookup](https://github.com/aimanlahmamsi/screenshots/blob/master/LMS_Screenshots/24-borrower_look-Up.png)

-Clicking on a borrower redirects users to the Borrower Info page.

![Borrower Info](https://github.com/aimanlahmamsi/screenshots/blob/master/LMS_Screenshots/25-view_Borrower_Info.png)

![Borrower Info editing](https://github.com/aimanlahmamsi/screenshots/blob/master/LMS_Screenshots/26-edit_Borrower_Info.png)

![Borrower Info edited](https://github.com/aimanlahmamsi/screenshots/blob/master/LMS_Screenshots/27-success_editing.png)

![Borrower Info Histories](https://github.com/aimanlahmamsi/screenshots/blob/master/LMS_Screenshots/28-borrowing_hostory.png)

#### New Borrower

-Users can enter details and add a new borrower to the system.

![New Borrower](https://github.com/aimanlahmamsi/screenshots/blob/master/LMS_Screenshots/29-add_New_Borrower.png)

### Reports Section

Under the **Reports** dropdown, users can access transactional reports:
####Look-Up

The Transactions Look-up page displays all transactions and allows searching based on transaction details:

-Users can search for specific transactions based on various parameters.

![Transactions Look-Up](https://github.com/aimanlahmamsi/screenshots/blob/master/LMS_Screenshots/30-all_Transactions.png)

-Clicking on a transaction number redirects users to the Transaction Info page.
![Transaction info](https://github.com/aimanlahmamsi/screenshots/blob/master/LMS_Screenshots/31-transacton_Info.png)
![Transaction info](https://github.com/aimanlahmamsi/screenshots/blob/master/LMS_Screenshots/32-edit_Transaction_Info.png)


### Conclusion

This visual guide serves as an aid to understanding the navigation and functionalities of The Library Management System. I hope this visual walkthrough enhances your experience in exploring the application.






