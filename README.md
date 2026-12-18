---
title: SoilGuard AI Soil Quality Checker
emoji: 🌱
colorFrom: green
colorTo: yellow
sdk: docker
app_port: 7860
pinned: false
---

# SoilGuard: AI Soil Quality Checker

Flask + TensorFlow web application that predicts soil type (`Alluvial`, `Black`, `Clay`, `Red`) from uploaded images and provides crop, fertilizer, watering, weather, agricultural news, and government scheme recommendations.

## Environment Secrets (Space Settings → Variables and secrets)
- `OPENWEATHER_API_KEY`: OpenWeather API key for location-based weather and watering advice.
- `NEWSAPI_API_KEY`: NewsAPI key for live agricultural news on `/agri-news`.
