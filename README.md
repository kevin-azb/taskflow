# TaskFlow – Simple Task Manager

## 1. Problem Statement & Idea

Many people need a simple way to organize daily tasks without using complex productivity tools. The idea behind TaskFlow was to create a lightweight, easy-to-use task manager that runs entirely in the browser and can be accessed from anywhere through a public URL. The project demonstrates how a web application can be built using only front-end technologies and deployed using basic web infrastructure without a backend.

The main goal was to understand how websites are structured, hosted, and delivered to users over the internet while creating a functional and realistic application.

---

## 2. Application Features

TaskFlow includes the following features:

- Add new tasks
- Assign optional due dates
- Add optional notes for tasks
- Mark tasks as completed or active
- Delete tasks
- Search tasks by keywords
- Filter tasks by:
  - All
  - Active
  - Completed
  - Due Today
  - Overdue
- Automatic sorting by due date
- Visual highlight for overdue tasks
- Task statistics display:
  - Number of active tasks
  - Tasks due today
  - Total tasks
- Data persistence using browser localStorage
- Responsive design for both mobile and desktop
- Clean black-and-white interface for readability

---

## 3. Technology Stack

- **HTML** – Provides the structure of the application
- **CSS** – Handles layout, responsiveness, and visual design
- **JavaScript** – Implements logic, filtering, task handling, and local storage
- **LocalStorage** – Stores tasks in the browser
- **GitHub Pages** – Used for deployment and hosting

---

## 4. How to Run the App Locally

To run the application on your computer:

1. Download or clone the project repository.
2. Navigate to the project folder.
3. Open the `index.html` file in any modern web browser.

Optional method:
- Use a Live Server extension in a code editor to run the application with automatic refresh during development.

---

## 5. Deployment Process

This project was deployed using **GitHub Pages**, which allows static websites to be hosted directly from a GitHub repository.

Steps followed:
1. Upload the project files to a GitHub repository.
2. Go to the repository settings.
3. Enable GitHub Pages under the "Pages" section.
4. Select the main branch as the source.
5. GitHub generates a public URL for access.

Live Application Link:  
https://kevin-azb.github.io/taskflow

---

## 6. Hosting Platform Used and Why

**Hosting Platform:** GitHub Pages

GitHub Pages was chosen because:
- It is free to use
- It supports static websites
- It is easy to configure
- It automatically updates when changes are pushed
- It provides a public URL for sharing

This makes it ideal for student projects and prototypes.

---

## 7. Explanation of Basic Web Infrastructure

This project demonstrates how web infrastructure works when a user accesses a website.

1. A user enters the website URL into their browser.
2. The browser sends a request to the Domain Name System (DNS).
3. DNS translates the domain name into an IP address.
4. The browser sends an HTTP request to the web server.
5. The web server (GitHub Pages) returns the HTML, CSS, and JavaScript files.
6. The browser renders the website and executes the JavaScript.
7. Any interaction is handled directly in the browser.

---

## 8. Web Infrastructure Overview

Key components involved:

**Browser**  
Responsible for sending requests, loading files, rendering the interface, and running JavaScript.

**DNS**  
Converts the domain name into an IP address to locate the server.

**Web Server**  
GitHub Pages acts as the web server that delivers static files.

**Static Files**  
HTML, CSS, and JavaScript files are served directly without backend processing.

Flow of interaction:

User → Browser → DNS → Internet → Web Server → Static Files → Browser Rendering

---

## 9. Assumptions and Design Choices

- The application is designed for modern web browsers.
- Tasks are stored locally and do not sync across devices.
- A black-and-white theme was chosen for simplicity and professionalism.
- The Inter font was used for readability.
- The interface is kept minimal to maintain performance.
- No backend or database was used, as required by the assignment.

---

## Conclusion

TaskFlow demonstrates how a functional web application can be built and deployed using only front-end technologies. The project shows an understanding of web servers, static hosting, browser interactions, and deployment processes while maintaining usability and clean design.