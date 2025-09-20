Sales Analytics Dashboard
This repository contains the complete MERN stack solution for the MERN Stack Developer Assignment for Shanture's Fresher Hiring Challenge. The project is a Sales Analytics Dashboard that demonstrates skills in data aggregation, backend API development, and modern React UI design.

The application is built to process and visualize sales data, providing key insights through interactive charts and tables that can be filtered by a custom date range.

Key Features
Date-Range Filtering: Filter all analytics data by selecting a custom start and end date.

Data Aggregation: The backend processes raw sales data to calculate key metrics.

Core Metrics: Displays total revenue, average order value, and total orders.

Top 5 Reports: Generates lists of the top 5 most-sold products and top 5 highest-spending customers.

Regional Insights: Visualizes revenue distribution across different regions using a bar chart.

Responsive Design: The frontend is built to be a mobile-friendly and intuitive user experience.

Tech Stack
Backend
Node.js & Express.js: For building a RESTful API.

MongoDB: Preferred database for its powerful aggregation pipelines.

Mongoose: For elegant MongoDB object modeling.

Frontend
React.js: For building a dynamic and component-based user interface.

echarts-for-react: A library for creating interactive data visualizations.

Project Structure
The codebase is organized in a "monorepo" style, with the backend and frontend residing in a single repository for easy management and deployment.

project-root/
├── backend/
│   ├── models/
│   ├── controllers/
│   ├── routes/
│   ├── server.js
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   ├── services/
│   │   ├── App.js
│   │   ├── index.js
│   ├── public/
├── README.md
├── package.json

Installation & Setup
Follow these steps to set up and run the project locally.

1. Database Setup & Seeding
This project uses MongoDB as its database. You can use a local instance or a cloud-hosted solution like MongoDB Atlas.

Navigate to the backend/ directory.

Install backend dependencies: npm install

Ensure your MongoDB server is running.

Update the database connection string in your backend configuration (server.js or a separate config file).

Run the seeding script to populate the database with sample data: node seed.js (or similar command depending on your script name).

2. Backend API
From the backend/ directory, start the server: npm start

The API will be available at http://localhost:3000.

3. Frontend Application
Navigate to the frontend/ directory.

Install frontend dependencies: npm install

Start the React development server: npm start

The application will now be running on http://localhost:3000 (or another port) and will automatically connect to your backend API.

API Endpoints
The frontend consumes data from the following RESTful API endpoints:

Total Revenue: GET /analytics/revenue?startDate={date}&endDate={date}

Average Order Value: GET /analytics/average?startDate={date}&endDate={date}

Total Orders: GET /analytics/orders?startDate={date}&endDate={date}

Top 5 Products: GET /analytics/top-products?startDate={date}&endDate={date}

Top 5 Customers: GET /analytics/top-customers?startDate={date}&endDate={date}

Regional Revenue: GET /analytics/region-revenue?startDate={date}&endDate={date}

Evaluation Checklist
This project aims to fulfill the core requirements of the assignment, focusing on:

Technical Skills: Demonstrated by the correct implementation of MongoDB aggregation pipelines, RESTful APIs, and a modular React frontend.

Data Aggregation: The backend accurately aggregates data based on the provided date range.

Frontend Quality: A clean, responsive, and intuitive user interface with effective data visualization.

Documentation: A comprehensive README.md and well-commented code.

Feel free to explore the code, test the functionality, and provide feedback on the implementation.