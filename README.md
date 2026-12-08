# AI Study Assistant

A web app built with Python, Gradio, and the Google Gemini API. You can ask any question and switch between two response styles (Friendly or Academic) depending on how you want the topic explained.

## Live Demo
[Open Study Assistant](https://study-assistant-1-dheg.onrender.com/)

Note: This runs on Render's free tier, so if it hasn't been used recently, it takes about 30–50 seconds to wake up on the first load.

## What it does
- Lets you switch between a casual, analogy-based tutor (Friendly) and a more formal, structured explanation (Academic)
- Keeps the Gemini API key hidden on the backend using environment variables
- Auto-deploys to Render whenever changes are pushed to `main`

## Built with
- Python 3
- Gradio
- Google GenAI SDK (`gemini-3.5-flash-lite`)
- Render
