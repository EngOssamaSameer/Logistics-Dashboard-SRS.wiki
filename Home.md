# Logistics Dashboard
## Actors(2types of users):
*   Admin
*   Supervisor
# Requirements:
1. > ###    To manage their inventory, admin or supervisors must first log into the Logistics dashboard.
1. > ###    Admin can manage warehouses ( add, update, delete and list).
1. > ###    Each warehouse has its own set of products, which the admin control.
1. > ###    Admin can manage supervisors ( add, update, delete and list).
1. > ###    Supervisor should be assigned to only one warehouse.
1. > ###    Supervisor can request to increase or decrease the stock quantity of the product per warehouse, and this request should be approved by the admin.

#  Admin User:
1. > ###    Login/ Logout
1. > ###    Manage warehouses (CRUD)
1. > ###    Manage products per warehouses (CRUD)
1. > ###    Manage supervisor (CRUD)
1. > ###    Accept or declined stock requests by supervisor (CRUD)
1. > ###    Show history of stock requests for all supervisors
#  Supervisor User:
1. > ###    Login/ Logout.
1. > ###    See products related to the warehouse assigned to him.
1. > ###    Send request to the admin with the increase or decrease stock quantity of a specific product.
1. > ###    Show ahistory of stock requests related to his account only

##  DatabaseModels:
>   DBdesign (Schema) is required