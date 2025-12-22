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


## 📊 Visuals

![Top 35 Cities to Visit in France](maps/top_cities_to_visit_in_france.png)
![Best Rated Hotels in France](maps/best_rated_hotels_in_france.png)
![Top 5 Destinations Map](maps/top_destinations_map.png)
![Top 20 Hotels Map](maps/top_hotels_map.png)


## 📁 Deployment

Data is stored in S3 and mirrored in a SQL database hosted on AWS RDS.



