# Explainit-
AI-powered explanations tailored to how students understand.

# ExplainIt

ExplainIt is an AI-powered educational web application that explains complex topics at the level students actually understand.

## Inspiration
Students often struggle because lessons are explained at the wrong level. ExplainIt adapts explanations to match how learners think.

## What It Does
Users paste any topic or question and choose an explanation level:
- Explain like I’m 8
- Explain like I’m 12
- Explain like I’m in high school

The system generates:
- A clear explanation
- A real-world analogy
- A short quiz with the correct answer

## Built With
- HTML
- CSS
- JavaScript
- PHP
- MySQL
- Google Gemini AI API

## How It Works
- Frontend sends user input via AJAX
- PHP backend constructs structured prompts
- Gemini AI returns level-based explanations
- Results are displayed instantly
- Requests are stored in MySQL

## Setup
1. Clone the repository
2. Add your Gemini API key in `config.php`
3. Import `db.sql` into MySQL
4. Run on a local PHP server (XAMPP/LAMP)

## Hackathon
Built for NorCal Hacks – Education Track
