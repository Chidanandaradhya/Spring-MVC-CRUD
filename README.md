🎬 Spring MVC Movie CRUD Application

A fully functional Spring MVC CRUD web application for managing movies.
Users can add, view, update, and delete movie records with a clean UI and responsive design.
This project demonstrates the complete flow of Spring MVC → Service → DAO → Database, along with JSP views styled using modern CSS.

🚀 Features
✅ CRUD Operations
Add Movie – Enter movie name, image URL, rating, and genre
View Movies – Display all movies in a responsive table with posters
Edit Movie – Update movie details through a pre-filled form
Delete Movie – Remove movie records with one click

🎨 User Interface
Simple & clean UI
Bootstrap-based styling
Centered forms for Add/Edit
Beautiful movie table layout

🛠️ Backend
Spring MVC Architecture
Controller → Service → DAO → Model
JSP views
Hibernate

📌 Project Flow

1️⃣ Home Page
The home page shows two options:
Add Record
View Record

2️⃣ Add Movie
Displays a form to input:
Movie name
Image URL
Rating
Genre
After submission → Movie saved → Redirect to list view.

3️⃣ View Movie List

Displays a table of movies with:
Poster image
Name
Genre
Rating
Edit / Delete buttons

4️⃣ Edit Movie

When clicking Edit, user sees a form with pre-filled details from the selected movie.

5️⃣ Delete Movie

Deletes the selected movie and refreshes the table.

**🧱 Project Structure**

src/main/java/com.app
│── controller/
│── service/
│── dao/
│── model/
└── webapp/
    └── WEB-INF/views/
        │── index.jsp
        │── addRecord.jsp
        │── view.jsp
        └── edit.jsp

🔧 Technologies Used

Java
Spring MVC
JSP
Bootstrap
Hibernate
MySQL

🌐 Screenshots

🏠 Home Page

<img width="1894" height="943" alt="Screenshot 2025-12-10 120127" src="https://github.com/user-attachments/assets/d9bc8ceb-9174-4413-b678-82d247f47c37" />

Displays options to add or view movies.

➕ Add Movie

<img width="1899" height="949" alt="Screenshot 2025-12-10 120149" src="https://github.com/user-attachments/assets/2ed2d03c-7ad1-4c65-9477-697b73c7e5ba" />

A centered form to add a new movie.

📄 Movie List

<img width="1898" height="945" alt="Screenshot 2025-12-10 120227" src="https://github.com/user-attachments/assets/94a191f5-bbbf-4047-8615-4f5ddb873808" />

Shows all movies with poster, name, genre, rating, and actions.

✏️ Update Movie

<img width="1898" height="953" alt="Screenshot 2025-12-10 120252" src="https://github.com/user-attachments/assets/9c04d0ca-76d6-4be5-87f7-7b8e9c9b1812" />

Editable form pre-filled with movie details.

⚙️ How It Works Internally

Controller Layer
Handles HTTP requests (@GetMapping, @PostMapping).

Service Layer
Contains business logic (fetch, save, update, delete).

DAO Layer
Interacts with database using Hibernate/JPA.

View Layer (JSP)
Displays forms, tables, and UI components.

🔥 Why This Project Is Useful

Best for learning Spring MVC
Shows a complete CRUD implementation
Clean UI makes it useful for portfolio projects
Perfect for interviews (shows MVC knowledge + CRUD flow)

📌 Conclusion

This Movie Management System is a straightforward, clean, and practical example of Spring MVC CRUD operations.
It showcases complete request handling, service-layer logic, database integration, and a polished UI.
