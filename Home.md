 Logistics Dashboard
 ● Actors(2types of users):
 • Admin
 • Supervisor
 ● Requirements:
 • To manage their inventory, admin or supervisors must first log into the Logistics dashboard.
 • Admin can manage warehouses ( add, update, delete and list).
 • Each warehouse has its own set of products, which the admin control.
 • Admin can manage supervisors ( add, update, delete and list).
 • Supervisor should be assigned to only one warehouse.
 • Supervisor can request to increase or decrease the stock quantity of the product per
 warehouse, and this request should be approved by the admin.
 1. Admin User:
 • Login/ Logout
 • Manage warehouses (CRUD)
 • Manage products per warehouses (CRUD)
 • Manage supervisor (CRUD)
 • Accept or declined stock requests by supervisor (CRUD)
• Show history of stock requests for all supervisors
 2. Supervisor User:
 • Login/ Logout.
 • See products related to the warehouse assigned to him.
 • Send request to the admin with the increase or decrease stock quantity of a
 specific product.
 • Show ahistory of stock requests related to his account only.
 ● DatabaseModels:
 • DBdesign (Schema) is required
