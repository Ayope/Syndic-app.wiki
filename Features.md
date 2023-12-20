# Authentication : 
**`Login:`** User can access application features based on his role by providing his email and password. <br>
**`forgot password:`** If the user forgets his email user can provide his email and the app will send a mail with the reset password link. <br>
**`reset password:`** User can access a page from the link in his email a reset password page where he provides a new password and a confirmed password in order to change his password. <br>
**`Logout:`** After the user logs in the user can click on the logout button in order to end his session on the application and go back to the login page. <br>

# Features:
**`Gérer les appartements (Manage Apartments):`** This section includes the creation and modification of apartments, allowing users to add new apartments and edit existing details. A deletion functionality is also implemented to remove apartments from the system.

**`Gérer les clients (Manage Clients):`** Users can assign apartments to clients, with functionality to add new clients, edit details, and delete clients from the system.

**`Gérer les paiements (Manage Payments):`** This feature manages monthly payments for each apartment, allowing users to add new payments and modify existing records.

**`Imprimer la facture (Print Invoice):`** A functionality to generate and print invoices for each apartment's payment is included, ensuring that all necessary details are incorporated into the invoice template.

# Security: 
**`JSON web token:`** The application use jwt for verification of user operation using the package [jsonwebtoken](https://www.npmjs.com/package/jsonwebtoken)