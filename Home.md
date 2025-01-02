
## Library Management System - Visual Guide

### Introduction

This is a visual guide for the Library Management System (LMS) application. It offers a step-by-step walkthrough accompanied by screenshots, illustrating the application's flow and functionalities.

### [Frontend Repo](https://github.com/PX201/library-management-system-frontend)
### [Backend Repo](https://github.com/PX201/library-management-system-rest-api)


### Home Page

The Home Page serves as the entry point to the LMS. To access the administrative features:

1. Click on the **Admin** button located at the top-right corner.
2. This action will direct you to the **Login Page**.

![Home Page](https://github.com/PX201/library-management-system-frontend/assets/47940353/04a936ba-03d5-421d-9cb0-6a2473d787e9)


### Login Page

Upon clicking the Admin button, users are redirected to the Login Page. Here, users can authenticate themselves to access the dashboard.

![Login Page](https://github.com/PX201/library-management-system-frontend/assets/47940353/66ba003d-5c2c-47de-b602-14186f9c9056)

### Dashboard

Successful login leads to the Dashboard, offering a comprehensive view of the application's features:

 - The top-right corner displays a dropdown menu based on user roles:
  - For users with an **Admin** role:
    - The dropdown shows sections for **Account**, **Users**, and **Logout**.
  - For users with a **Librarian** role:
    - The dropdown shows sections for **Account** and **Logout**.

![Dropdown for Admin](https://github.com/PX201/library-management-system-frontend/assets/47940353/e9458ce6-ad2c-4f27-8af9-6893931089ac)


![Dropdown for Admin](https://github.com/PX201/library-management-system-frontend/assets/47940353/bbbcf56b-afd1-4ca8-8084-bc307c5a828b)



- The off-canvas sidebar becomes available post-authentication providing easy navigation to various sections:
  - **Books:** Manages book-related operations.
  - **Borrowers:** Manages borrower-related functionalities.
  - **Reports:** Accesses transactional reports.

![Dashboard & Off-canvas](https://github.com/PX201/library-management-system-frontend/assets/47940353/8bf5ba89-40ff-4b70-bb1c-7619509bc3b2)


### Account Section

Under the **Account** section, users can view their information and perform updates:

- Users can access and update their information, including password changes.

![Account Page](https://github.com/PX201/library-management-system-frontend/assets/47940353/740b4463-ed8d-4852-9e69-294bf4c7dfbe)


![Account Page](https://github.com/PX201/library-management-system-frontend/assets/47940353/1cfd84d4-ddc3-4a1b-8dbe-d558a990bc9f)


![Account Page](https://github.com/PX201/library-management-system-frontend/assets/47940353/0116e731-9b77-499a-aad3-fbc9d8c54413)



### Users Section (Admin Only)

For users with an **Admin** role, the **Users** section displays all users with the ability to update their roles or delete them:

- Admins can manage user roles and perform necessary actions.

![Users Page - Admin Only](https://github.com/PX201/library-management-system-frontend/assets/47940353/6835115c-186d-46ac-8477-de407aa4c66e)


![Users Page - Admin Only](https://github.com/PX201/library-management-system-frontend/assets/47940353/270a8c66-c5c3-453b-aa7c-e048f7191e93)


![Users Page - Admin Only](https://github.com/PX201/library-management-system-frontend/assets/47940353/f08f8757-5d18-4ac6-9364-fdb78ea64272)



### Logout Section

The **Logout** section allows users to log out from the application:

- Clicking **Logout** will log the user out and redirect them to the Login Page.


### Books Section

Under the **Books** dropdown, users can access various functionalities:

#### Book Issue (Check-out)

Facilitate the process of borrowing books, users can check out books using this functionality.

![Book Issue](https://github.com/PX201/library-management-system-frontend/assets/47940353/0d5d474c-be32-4681-b44c-945ba3f292a1)

![Book Issue](https://github.com/PX201/library-management-system-frontend/assets/47940353/ad60b45a-91be-4ff5-a84c-99fb8e811dfc)


![Book Issue](https://github.com/PX201/library-management-system-frontend/assets/47940353/9bf957d7-6836-46ad-863d-05abbba4b9d6)


-Users are redirected to the Dashboard with the option of viewing and printing the receipt.

![Book Issue receipt](https://github.com/PX201/library-management-system-frontend/assets/47940353/ee099fff-fdd4-49e6-ac96-11914dca60b9)


#### Book Return

Book return manages the check-in process for returning books to the library.

-Users can access every transaction by the **Transaction Number** (can be found on the receipt) or the **Borrower number** and the **Book ISBN**.

![Book Return](https://github.com/PX201/library-management-system-frontend/assets/47940353/c9ea9a9f-f194-4cfb-afbf-6d6f5bc23275)


![Book Return](https://github.com/PX201/library-management-system-frontend/assets/47940353/d4fce6db-751d-4107-94f2-b846ca9657f9)


![Book Return](https://github.com/PX201/library-management-system-frontend/assets/47940353/a78a3cd8-0c4a-44cf-9750-59aaa4274a0c)


![Book Return](https://github.com/PX201/library-management-system-frontend/assets/47940353/9582ac36-5e8b-4d35-8411-b16d5ebc25e9)


-Users are redirected to the Dashboard with the option of viewing and printing the receipt.

![Book Return](https://github.com/PX201/library-management-system-frontend/assets/47940353/6f2e733d-3d6a-440b-bc7c-24712f9ed4ff)



#### Book Lookup

The Book Lookup page displays existing books and offers search functionality based on title, author, or book ISBN:

![Book Lookup](https://github.com/PX201/library-management-system-frontend/assets/47940353/625ef35f-8686-467d-b2bf-299b107d017e)


-Users can search using keywords related to the title, author, or ISBN to find specific books.

![Book Lookup By Author](https://github.com/PX201/library-management-system-frontend/assets/47940353/af9d1cb4-ea7b-4bea-aa81-c9d2e6518ae3)


![Book Lookup By Title](https://github.com/PX201/library-management-system-frontend/assets/47940353/a43db92b-54eb-4c95-906a-7ccf98518daf)


![Book Lookup By ISBN](https://github.com/PX201/library-management-system-frontend/assets/47940353/09787985-6a36-4af8-8416-e9b75acacd30)


-Clicking on a book redirects users to the Book Info page.

![Book Book Info](https://github.com/PX201/library-management-system-frontend/assets/47940353/5d0ab8bf-670d-4831-8fab-e95dce1ad2b5)


![Book Book Info](https://github.com/PX201/library-management-system-frontend/assets/47940353/9cb33519-a374-46cc-8c92-34099af97065)



#### New Book
Users can add a new book and another non-existed genre to this page.

![New Book](https://github.com/PX201/library-management-system-frontend/assets/47940353/8a4d885a-99b9-41dd-a86b-74b858344e76)


### Borrowers Section

Under the **Borrowers** dropdown, users can perform the following actions:

#### Borrower Lookup
The Borrower Lookup page displays all borrowers and facilitates searching using keywords (email, phone number, or last four digits of the phone number):

-Users can search for specific borrowers based on keywords.
![Borrower Lookup](https://github.com/PX201/library-management-system-frontend/assets/47940353/ea37efe9-74e8-4f8f-a31a-e03ebae4c139)


-Clicking on a borrower redirects users to the Borrower Info page.

![Borrower Info](https://github.com/PX201/library-management-system-frontend/assets/47940353/1db23e5a-6256-473c-96ec-232487e482a3)


![Borrower Info editing](https://github.com/PX201/library-management-system-frontend/assets/47940353/418b2c02-071a-4bc6-8769-372b06005a8b)


![Borrower Info edited](https://github.com/PX201/library-management-system-frontend/assets/47940353/8eba260d-8db7-44b0-96d8-a5a73eee735d)


![Borrower Info Histories](https://github.com/PX201/library-management-system-frontend/assets/47940353/bf0c3672-0b37-4b8f-aa7a-aceb0bc02954)


#### New Borrower

-Users can enter details and add a new borrower to the system.

![New Borrower](https://github.com/PX201/library-management-system-frontend/assets/47940353/0d094faf-fac9-429f-9fc6-90cbca63f48f)


### Reports Section

Under the **Reports** dropdown, users can access transactional reports:
####Look-Up

The Transactions Look-up page displays all transactions and allows searching based on transaction details:

-Users can search for specific transactions based on various parameters.

![Transactions Look-Up](https://github.com/PX201/library-management-system-frontend/assets/47940353/3eaae82b-0a73-4521-b44c-87a423cc1c90)


-Clicking on a transaction number redirects users to the Transaction Info page.
![Transaction info](https://github.com/PX201/library-management-system-frontend/assets/47940353/85ce511e-6b99-42f5-ba9c-abd664eba7cd)
![Transaction info](https://github.com/PX201/library-management-system-frontend/assets/47940353/4d77d048-ffd0-4d10-bf27-4d44290950a9)



### Conclusion

This visual guide serves as an aid to understanding the navigation and functionalities of The Library Management System. I hope this visual walkthrough is helping you explore the application.






