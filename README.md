# Restaurant AI Agent — Cafe Jodhpur
An AI-powered restaurant assistant that handles menu queries, table bookings, and availability checks with dynamic business rules.

## Features
- Real menu data from JSON file
- Table booking system
- Dish availability check
- Food recommendations
- Dynamic business rules from rules.json
- Out-of-scope query blocking
- Persistent memory — Supabase PostgreSQL
- Structured response format

## Tech Stack
- Python 3.12
- Groq API — LLaMA 4 Scout
- Supabase — PostgreSQL
- Dynamic JSON configuration

## Setup
1. Clone the repo
2. Install dependencies
pip install groq supabase python-dotenv requests
3. Add .env file with API keys
4. Add rules.json with business rules
5. Run python restaurant_agent.py

## What I Learned
- Production-level prompt engineering
- Output format control
- Code-level business rules filtering
- Hallucination prevention
- Dynamic configuration management
