## Server-side Endpoints documentation :  
You can access SWAGGER API documentation after you clone and run the project on http://localhost:5000/api-docs

## Client-side Endpoints documentation :

**`/ & /home:`**
Redirects to the home page. This route is inaccessible without authentication. The IsNotAuth component renders the Home component for unauthenticated users.

**`/register:`**
Redirects to the register page. Authentication is required, and the IsAuth component renders the RegisterPage component for authenticated users.

**`/login:`**
Redirects to the login page. Authentication is required, and the IsAuth component renders the LoginPage component for authenticated users.

**`/forgot:`**
Redirects to the forgot password page. Authentication is required, and the IsAuth component renders the ForgotPassword component for authenticated users.

**`/reset/:token:`**
Redirects to a reset password page automatically after requesting a reset password. Authentication is required, and the IsAuth component renders the ResetPassword component for authenticated users.

**`/verify?token:`**
Redirects to a verify page automatically after clicking the verification link in the email. Authentication is required, and the IsAuth component renders the VerifyAccount component for authenticated users.

**`/add_apartment:`**
Allows users to add a new apartment. Authentication is required, and the IsNotAuth component renders the AddApartment component for unauthenticated users.

**`/apartments:`**
Displays a list of apartments. Authentication is required, and the IsNotAuth component renders the Apartments component for unauthenticated users.

**`/apartments/:id:`**
Allows users to update details of a specific apartment. Authentication is required, and the IsNotAuth component renders the UpdateApartment component for unauthenticated users.

**`/payments:`**
Displays a list of payments. Authentication is required, and the IsNotAuth component renders the Payments component for unauthenticated users.

**`/payments/:id:`**
Allows users to update details of a specific payment. Authentication is required, and the IsNotAuth component renders the UpdatePayment component for unauthenticated users.

**`/clients:`**
Displays a list of clients. Authentication is required, and the IsNotAuth component renders the Clients component for unauthenticated users.

**` * (Wildcard):`**
Redirects to the Page Not Found component for any undefined routes. No specific access restriction is specified, and the PageNotFound component is rendered.