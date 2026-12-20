# Travlr Getaways | CS 465 Final Project
Jonathan Perez — Southern New Hampshire University — December 2026

This coursework application provides an Express/Handlebars public travel catalog, a MongoDB/Mongoose REST API, and an Angular administration SPA with JWT authentication. The admin interface supports viewing, adding, editing and deleting trip packages. The full client scenario also calls for customer booking, itineraries, search filters and customer management; those are future features, not implemented in this submission. The course authentication layer treats registered users as administrators; production use would require role-based authorization and restricted registration, stronger password hashing, HTTPS and hardened token handling.

## Course reflection

### Architecture

My Travlr Getaways project used two approaches to frontend development. The customer-facing website used Express routes and controllers with Handlebars templates to generate HTML on the server. JavaScript handled routing, application logic, and retrieving trip data. The administrative side used an Angular single-page application (SPA), with TypeScript, HTML, and Bootstrap CSS. Unlike the traditional customer-facing pages, the SPA updates its components and navigates between views without requiring a full page reload. Both approaches use the same Express REST API, allowing customers and administrators to access consistent trip information.

I used MongoDB because its NoSQL document model works well with the JavaScript-based MEAN stack. Trip information, such as a trip code, resort, price, and description, can be stored as a document without requiring multiple relational tables. MongoDB provides flexibility as data requirements evolve, while Mongoose schemas add structure and validation. Keeping database operations behind the API also helps separate the presentation layer from data storage.

### Functionality

JavaScript is a programming language used to implement application behavior, while JavaScript Object Notation (JSON) is a text-based data format used to exchange information. For example, the Express API returns trip records in JSON, and the Angular data service converts the response into data that its components can display. The customer-facing travel controller also retrieves JSON from the API before rendering the Handlebars view. This shared format connects both frontends to the backend without allowing either browser to communicate directly with MongoDB.

Throughout the project, I refactored the original static HTML pages into an MVC structure and moved database access into the app_api directory so both interfaces could use the REST API. I created reusable Handlebars header and footer partials and Angular components such as Trip Listing and Trip Card. I also centralized HTTP requests in TripDataService and used a JWT interceptor to attach authentication tokens to protected requests. These changes reduced duplicate code, improved maintainability, made troubleshooting easier, and provided a consistent user experience.

### Testing

REST API methods define the operation being requested, while endpoints identify the resource. I used Postman to test GET requests for retrieving trips, POST requests for creating trips, PUT requests for updating existing trips, and DELETE requests for removing trips. For example, GET /api/trips retrieves the catalog, while PUT /api/trips/:tripCode updates a particular trip. During development, I also resolved TypeScript compilation errors, CORS restrictions, and issues involving trip codes in request URLs.

Adding authentication introduced another layer of testing. Passport verifies credentials against salted and hashed passwords, and successful login returns a signed JSON Web Token (JWT). The Angular application attaches the token using the Authorization: Bearer header, and Express verifies it before allowing changes to trip records. I tested successful login, incorrect credentials, unauthorized requests, and an altered token. Incorrect credentials or invalid authorization returned HTTP 401, while an authorized update returned HTTP 200. I also verified that logging out hid administrative controls and that I could create, edit, and delete a test trip through the application. For example, I updated Sunset Reef Deluxe to Sunset Reef Premium and confirmed its new eight-day duration and $1,850 price appeared in the trip listing. This taught me that protecting the user interface alone is insufficient; the API must enforce access restrictions as well.

### Reflection

This course helped me move closer to my professional goals in computer science by giving me experience developing an application across the frontend, backend, database, and security layers. I improved my skills in JavaScript, TypeScript, Angular, Express, MongoDB, REST API development, and Postman testing. I also became more comfortable debugging issues across multiple parts of an application instead of focusing on one programming language or component.

My interest in cybersecurity and understanding how computer systems operate made the authentication portion especially valuable. Implementing JWT authentication, password hashing, and protected routes helped me understand the importance of incorporating security throughout software development. The completed Travlr project gives me a practical example of full stack development to share with potential employers. Moving forward, I would like to strengthen my skills in automated testing, secure application design, and deployment so I can build more reliable applications.

## Project structure

- `app_server/`: Express MVC routes, controllers, and Handlebars views for customers.
- `app_api/`: REST endpoints, controllers, authentication, and Mongoose models.
- `app_admin/`: Angular administrative SPA, reusable components, services, and route guards.
- `data/` and `public/`: sample trip data and static assets.
- `.env.example`: placeholder configuration; create a separate local `.env` and keep it private.

## Local setup (Windows PowerShell)
Use a Node.js version compatible with the locked Angular 22 dependencies (the project was developed with Node 26 and npm 11). Install MongoDB Community Server locally and start its service. Extract this archive and open the `travlr` directory in VS Code.

```powershell
npm ci
Copy-Item .env.example .env
node -e "require('fs').writeFileSync('.env','JWT_SECRET='+require('crypto').randomBytes(32).toString('hex')+'\n')"
```
The last command creates a unique local secret. Do not commit `.env`. On a fresh database only, initialize sample trip data:

```powershell
node app_api/models/seed.js
npm start
```
**Warning:** the seed script deletes existing trip documents before inserting the sample records. Do not reseed a database you want to preserve. The seed includes three original reef trips and a reproducible sample Sunset Reef Deluxe with a demonstration date/code.

Open a second terminal from `travlr`:

```powershell
cd app_admin
npm ci
npx ng build
npm start
```
Public home: http://localhost:3000/ ; dynamic trip catalog: http://localhost:3000/travel ; Angular admin: http://localhost:4200/ ; login: http://localhost:4200/login .

## Register a classroom test account
In Postman, send POST http://localhost:3000/api/register with a JSON body containing `name`, `email` and `password`. Use a new fictional email and a unique test password. A successful request returns a JWT. Then log in through the Angular interface with the same email and password. Registration is needed on a fresh database; the ZIP does not include MongoDB user records or secrets.

## Verification checklist
- GET /api/trips without authorization returns a JSON array (200).
- POST /api/login with valid credentials returns a token (200); invalid credentials return 401.
- POST /api/trips and PUT /api/trips/:tripCode without a token return 401; an altered/expired JWT is rejected.
- In Angular, sign in, create a temporary trip, edit it, verify the public catalog reflects the update, then delete the test trip. Log out and check that add/edit/delete controls disappear. Direct navigation to /add-trip or /edit-trip/:code should redirect to /login.
- Verify the new public navigation and the Angular build on the local development machine before final submission.

The submission archive contains source code and lockfiles, not dependency directories, database contents or the actual `.env` file. Development is based on the CS 465 Full Stack Guide, Modules 1–7. AI assistance was used to review and organize the final project and documentation.
