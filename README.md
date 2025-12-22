# 🧭 Plan Your Trip with Kayak

This project was built as part of the Jedha Data Science and Engineering Fullstack Bootcamp. It helps users discover the best travel destinations in France based on real-time weather and hotel data.

## 🚀 Project Overview

Kayak's marketing team wants to recommend destinations based on:

- Weather forecasts
- Hotel ratings and availability

This app scrapes and analyzes data to rank cities and hotels, then visualizes the results using interactive maps.

## 📦 Features

- Weather data via OpenWeatherMap API
- Hotel data via Google Places API
- Interactive maps with Plotly (Top 5 destinations + Top 20 hotels)
- Cleaned and enriched data stored in AWS S3
- SQL database setup via AWS RDS

## 🛠️ Tech Stack

- Python (Pandas, Requests)
- Plotly for visualization
- AWS S3 & RDS for cloud storage
- Jupyter Notebook
- Git & GitHub

## 🔐 Environment Variables

Sensitive credentials (API keys, AWS access) are stored in a `.env` file and excluded from Git using `.gitignore`.

## 📂 Project Structure

    ├── data/ 
    ├── notebook/ 
    ├── maps/
    ├── instructions/  
    ├── .gitignore 
    ├── README.md


## 📊 Visualizations

### 1. Overview of All French Cities
![Top 35 Cities to Visit in France](maps/top_cities_to_visit_in_france.png)

### 2. Climate-Based Destination Analysis
![Sunniest Destinations in France](maps/sunniest_destinations_france.png)

### 3. Premium Accommodations
![Best Rated Hotels in France](maps/best_rated_hotels_in_france.png)

### 4. Top-Ranked Travel Destinations
![Top 5 Destinations Map](maps/top_destinations_map.png)

### 5. Recommended Hotels in Prime Locations
![Top Hotels Map](maps/top_hotels_map.png)


## 📁 Deployment

Data is stored in AWS S3 for scalable file storage and mirrored in a MySQL database hosted on AWS RDS for efficient querying and analysis.

## 🏃 Getting Started

1. Clone the repository
2. Install required packages: `pip install -r requirements.txt`
3. Set up your `.env` file with API keys
4. Run the Jupyter notebook: `jupyter notebook`

## 📧 Contact

Built by Agnès Heijligers as part of the Jedha Data Science and Engineering Bootcamp.