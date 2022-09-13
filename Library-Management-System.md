Technologies used
* Backend -> Django Framework
* Database -> MySql
* Frontend -> Bootstrap Library

***

System can perform follwing operations
* Library admin signup and login
* Library admin can perform CRUD operations on Books records when logged in
* Student view (when no user is logged in) to read all book records

***

System is divided into two main apps
1. lib_admin
2. books

### url mapping for all pages is done in main `library/urls.py`
### templates and static files are stored in common base level directories

***

## 1. lib_admin app
Responsible for library admin's **signup and login operations**

## 2. books app
Responsible for **CRUD operations** performed by admin on book's record