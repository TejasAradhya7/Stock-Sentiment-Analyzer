📈 Stock Portfolio & News Sentiment Analyzer (Front-End Dashboard)

Project Overview

Welcome! This is my hands-on exploration into building high-quality, data-driven financial dashboards. My goal was to move beyond basic CRUD applications and tackle complex data visualization, API integration, and front-end performance.

This project acts as a proof-of-concept, combining simulated stock data with a calculated News Sentiment Score in real-time. It demonstrates my ability to design analytical tools that are both functionally robust and visually engaging.

🛠️ Key Technologies: Skills Demonstrated

This application is built entirely within a single, self-contained index.html file, showcasing efficient deployment and development practices.

D3.js (v7) for Complex Visualization: Chosen to provide direct control over data-to-visual mapping, rendering a professional, responsive line chart for price history.

Tailwind CSS & Responsive Design: Used for rapid development, creating a clean, high-contrast, dark-themed UI that is optimized for viewing financial data across all devices.

API & Serverless Simulation: Leverages Asynchronous JavaScript (async/await) to simulate fetching and pre-processing data via a Serverless Function (e.g., AWS Lambda), proving readiness for full-stack integration.

Analytical Logic: Implements client-side JavaScript to calculate a mock News Sentiment Score (ranging from -100 to +100), showcasing comfort with implementing critical business logic.

🚀 Get Started & Usage Guide

This application runs purely in the browser—no complex installations or environments are needed.

Clone this repository to your local machine:

git clone <YOUR_GITHUB_REPO_URL>


Open the index.html file directly in your web browser.

Usage: Test the dynamic response by entering a ticker (e.g., TSLA or JPM) and clicking "Analyze." The chart and News Sentiment Score will update instantly, providing a quick visual check of the mock market mood.

🗺️ Future Enhancements

While a strong functional prototype, my roadmap for a full production version includes:

Real Backend Integration: Replacing mock functions with a Python (Flask/FastAPI) server to fetch genuine data from financial APIs.

User Persistence: Implementing user authentication to allow saving and tracking personalized portfolio lists in a database.

Advanced Visualization: Adding more chart types, such as volume bars and complex candlestick charts.

