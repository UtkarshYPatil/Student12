# Student 12 - FSD-II Practical Exam

## Program 1 (E06): Servlet Login with Predefined User Credentials

Folder: `Student12_P1`

Create a login form and a LoginServlet that validates three predefined users: admin/admin123, student/student123 and faculty/faculty123. For valid credentials, display a personalised welcome message; for invalid credentials, display a clear error and provide a link to try again. Do not display the password in the response. Keep the validation logic separate so it can later be replaced with database authentication.

Web app: open the folder in IntelliJ as a Maven project and deploy it to Tomcat 10/11 (e.g. SmartTomcat).

## Program 2 (H05): Online Shopping Order Workflow Using RequestDispatcher and Redirect

Folder: `Student12_P2`

Develop an online shopping order application using JSP/HTML and servlets. The order form must collect customer details, product, quantity and delivery option. An OrderServlet validates the input, calculates item total, discount and delivery charge, then places the calculated values in request attributes and forwards to an OrderSummary JSP using RequestDispatcher.forward(). For invalid input, use sendRedirect() to return to the order form with an appropriate status indicator. Demonstrate and explain getParameter() versus getAttribute(), forward versus redirect, and the difference in request handling.

Web app: open the folder in IntelliJ as a Maven project and deploy it to Tomcat 10/11 (e.g. SmartTomcat).
