# YouTube Growth – Sample Pack Metadata Generator

This is a small web app I built to experiment with improving the performance of my YouTube sample pack uploads.

As a music producer uploading boom bap / hip hop sample packs, I wanted to see if I could positively impact views by being more intentional about:

- Titles  
- Tags  
- Descriptions  
- Keyword structure  

Instead of guessing what works, I built this tool to standardize and test different metadata patterns.

---

## Why I Built This

There are hundreds of sample pack channels on YouTube. Some get solid traction, some don’t. I wanted to see:

- Do certain keywords consistently perform better?
- Does adding artist references help?
- Does formatting affect discoverability?
- Can structured metadata increase click-through or impressions?

This project was mainly an experiment to see if better metadata can positively impact my own channel’s views over time.

---

## How It Works

The app:

1. Takes in pack information (name, style, BPM, artist reference, free/paid).
2. Generates:
   - Multiple optimized title variations
   - SEO tag suggestions
   - A formatted description template
3. Uses a Python (FastAPI) backend deployed as a serverless function on Vercel.
4. Frontend is a simple HTML/CSS/JS interface.

It’s not AI-heavy. It’s mostly structured keyword logic based on patterns I’ve observed across sample pack channels.

---

## Live Demo

You can try it here:

👉 https://youtube-growth-one.vercel.app/

---

## Tech Stack

- Python (FastAPI)
- Vercel serverless functions
- Vanilla HTML / CSS / JavaScript
- Git + GitHub for version control

---

## Notes

This is not meant to be a full SaaS product.  
It’s a personal growth experiment to test whether more structured metadata can improve YouTube performance over time.

If it works, great.  
If not, I learned something anyway.
