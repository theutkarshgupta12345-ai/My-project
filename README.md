district,mandi,crop,price_per_quintal_inr,distance_km
Muzaffarpur,Bazar Samiti,Wheat,2420,12
Patna,Musallahpur Hat,Wheat,2580,75
Sheohar,Sheohar Mandi,Rice,2180,8
Sitamarhi,Sitamarhi Mandi,Maize,2090,32
Darbhanga,Darbhanga Mandi,Litchi,8500,45
# Frequently Asked Questions (FAQ)

### Who is MandiPulse built for?
Farmers, local traders, and agricultural stakeholders in Bihar.

### How is the best mandi chosen?
Not just by highest selling price—MandiPulse evaluates **net profit** after subtracting estimated transport costs based on route distance.

### Which languages are planned/supported?
Hindi, English, Bhojpuri, Bajjika, Maithili, Angika, and Magahi.
# Project Roadmap

- [x] Initial concept and Design Thinking framework
- [x] Interactive prototype and Google Site live embed
- [x] Support plan for 5 regional Bihar languages
- [ ] Live government API integration for daily mandi rates
- [ ] Voice-assisted crop and price search
- [ ] Offline-first PWA caching for low-network rural areas
- [ ] Weather and cold-storage alert module
# My-project
Smart india # MandiPulse — Bihar Smart Mandi & Profit Finder

- Live Site: https://drive.google.com/open?id=1LsoiOkc4z9M_ysCkOnp1CMKZ79UyuNbu

# MandiPulse — Bihar Smart Mandi & Profit Finder

- Live Site: https://sites.google.com/view/mandipulsecompletebiharcropfai/full-page-embed

# MandiPulse — Bihar Smart Mandi & Profit Finder

A mobile-first agri-tech prototype designed to help farmers across all **38 districts of Bihar** compare crop prices, calculate net profit after transport costs, and find the best mandi route.

## Live Demo
- [MandiPulse Smart Mandi Site](https://sites.google.com/view/mandipulsecompletebiharcropfai/full-page-embed)

## Key Highlights
- Coverage of **38 Bihar districts** and **200+ agricultural commodities**
- Shortest-path mandi routing using **Dijkstra's algorithm**
- Net profit estimation (selling price minus transport cost)
- Regional Bihar language support: **Bhojpuri, Bajjika, Maithili, Angika, and Magahi**

# Problem Statement

Farmers in Bihar often face three major challenges when selling their produce:

1. **Lack of price transparency:** Local farmers rarely know real-time rate differences between nearby mandis.
2. **Hidden transport costs:** A mandi offering a higher crop price can still result in lower net profit once distance and fuel/transport costs are included.
3. **Language barriers:** Most digital agri-platforms are limited to English or formal Hindi, making them harder to use for rural farmers.
# Core Features of MandiPulse

- **Multi-District Mandi Comparison:** Compare rates across all 38 districts of Bihar.
- **200+ Commodities:** Supports grains, vegetables, fruits, pulses, and cash crops.
- **Profit Finder:** Calculates net expected return after factoring in travel distance and transport expense.
- **Shortest-Path Routing:** Uses Dijkstra's algorithm to identify efficient mandi routes.
- **Navigation Support:** Direct Google Maps links for reaching the selected mandi.
- **Local Dialect Support:** Designed for Bhojpuri, Bajjika, Maithili, Angika, and Magahi speakers.
# Tech Stack & Approach

- **Frontend:** HTML, CSS, JavaScript (mobile-first Progressive Web App prototype)
- **Routing Logic:** Dijkstra's Shortest-Path Algorithm
- **Maps & Navigation:** Google Maps external route links
- **Web Showcase:** Google Sites embed
- **Version Control:** GitHub
# Project Roadmap

- [x] Initial concept and Design Thinking framework
- [x] Interactive prototype and Google Site live embed
- [x] Support plan for 5 regional Bihar languages
- [ ] Live government API integration for daily mandi rates
- [ ] Voice-assisted crop and price search
- [ ] Offline-first PWA caching for low-network rural areas
- [ ] Weather and cold-storage alert module
# Frequently Asked Questions (FAQ)

### Who is MandiPulse built for?
Farmers, local traders, and agricultural stakeholders in Bihar.

### How is the best mandi chosen?
Not just by highest selling price—MandiPulse evaluates **net profit** after subtracting estimated transport costs based on route distance.

### Which languages are planned/supported?
Hindi, English, Bhojpuri, Bajjika, Maithili, Angika, and Magahi.
# Contributing

Contributions, suggestions, and district-level mandi data improvements are welcome.

1. Fork this repository.
2. Create a new branch (`git checkout -b feature/your-idea`).
3. Commit your changes with a clear message.
4. Open a Pull Request describing what you improved.
.env
.DS_Store
node_modules/
*.log
*.tmp
MIT License

Copyright (c) 2027 Utkarsh Gupta

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT.
{
  "state": "Bihar",
  "total_districts": 38,
  "districts": [
    "Araria", "Arwal", "Aurangabad", "Banka", "Begusarai", "Bhagalpur",
    "Bhojpur", "Buxar", "Darbhanga", "East Champaran", "Gaya", "Gopalganj",
    "Jamui", "Jehanabad", "Kaimur", "Katihar", "Khagaria", "Kishanganj",
    "Lakhisarai", "Madhepura", "Madhubani", "Munger", "Muzaffarpur", "Nalanda",
    "Nawada", "Patna", "Purnia", "Rohtas", "Saharsa", "Samastipur",
    "Saran", "Sheikhpura", "Sheohar", "Sitamarhi", "Siwan", "Supaul",
    "Vaishali", "West Champaran"
  ]
}
{
  "region": "Bihar",
  "categories": {
    "grains": ["Rice (Dhan)", "Wheat (Gehu)", "Maize (Makka)"],
    "pulses": ["Lentil (Masoor)", "Gram (Chana)", "Pigeon Pea (Arhar)"],
    "vegetables": ["Potato (Aalu)", "Onion (Pyaaz)", "Tomato (Tamatar)", "Brinjal (Baingan)"],
    "fruits": ["Litchi (Shahi)", "Mango (Aam)", "Banana (Kela)", "Guava (Amrood)"]
  }
}
{
  "supported_languages": [
    "Hindi",
    "English",
    "Bhojpuri",
    "Bajjika",
    "Maithili",
    "Angika",
    "Magahi"
  ],
  "ui_labels": {
    "search_crop": "Fasal khojein / फसल खोजें",
    "nearest_mandi": "Sabse nazdeeki mandi",
    "net_profit": "Kul munafa (kharcha kat kar)"
  }
}
# Shortest-Path Routing (Dijkstra's Algorithm)

MandiPulse models districts and mandis as a weighted graph:
- **Nodes:** Villages, district centers, and mandis across Bihar.
- **Edges:** Road distance (in km) between two points.
- **Goal:** Find the shortest route and estimate transport cost so the farmer picks the mandi with the highest **net profit** (Selling Price - Transport Cost).
# Net Profit Formula

Net Profit = (Quantity in Quintals × Mandi Price per Quintal) - (Distance in km × Transport Rate per km)

Example:
- Wheat: 10 quintals
- Mandi A: ₹2,400/q, 10 km away (₹20/km) → ₹24,000 - ₹200 = ₹23,800
- Mandi B: ₹2,500/q, 80 km away (₹20/km) → ₹25,000 - ₹1,600 = ₹23,400

Mandi A gives ₹400 more net profit despite a lower selling price.
# Research & Design Thinking Notes

- **Target Users:** Small and marginal farmers across 38 Bihar districts.
- **Core Insight:** Farmers lose margin due to hidden transport expenses and lack of local-language price comparison.
- **Next Validation:** Pitch prototype to E-Cell and gather feedback from local mandi vendors.
# Research & Design Thinking Notes
# Research & Design Thinking Notes

- **Target Users:** Small and marginal farmers across 38 Bihar districts.
- **Core Insight:** Farmers lose margin due to hidden transport expenses and lack of local-language price comparison.
- **Next Validation:** Pitch prototype to E-Cell and gather feedback from local mandi vendors.
# Glossary

- **Mandi:** Regulated agricultural market where farmers sell produce.
- **Quintal:** Standard weight unit equal to 100 kg.
- **PWA:** Progressive Web App — a web app that behaves like a mobile app.
- **Dijkstra's Algorithm:** Graph algorithm used to calculate the shortest path.
# Changelog

## v0.1.0 (January 2027)
- Initialized `My-project` GitHub repository.
- Added live MandiPulse Google Site link.
- Added districts, crops, regional languages, and sample price datasets.
- Documented routing logic, profit formula, and roadmap.
# Changelog

## v0.1.0 (January 2027)
- Initialized `My-project` GitHub repository.
- Added live MandiPulse Google Site link.
- Added districts, crops, regional languages, and sample price datasets.
- Documented routing logic, profit formula, and roadmap.
