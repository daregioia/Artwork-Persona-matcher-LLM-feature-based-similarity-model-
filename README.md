# Artwork-Persona-matcher-LLM-feature-based-similarity-model-
> A Streamlit app that uses an LLM + a feature-based similarity model to match artworks with collector personas.

## 1. Overview

This project is a prototype of an **art collector persona recommender**:

- You upload an **artwork image** (including the label with artist name and title).
- A **multimodal LLM (Gemini 3 Pro)** analyses the image and the text on it.
- The model encodes the artwork into a **structured feature vector** (medium, style, themes, risk profile, display preferences, colour palette, etc.).
- A custom **similarity engine** scores the artwork against a set of **future collector personas**.
- The app returns the **top matching personas** for that artwork.

The goal is to explore how AI can support:

- art advisors and galleries in **positioning works** with the right collectors,
- strategic thinking around **future art buyers** and their preferences,
- data-driven approaches to **curatorial and commercial decisions**.

All personas included here are **synthetic and anonymised**; the focus is on the **methodology and architecture**, not on any specific client.

---

## 2. Key Features

-  **Multimodal understanding**: the LLM reads both image and text (artist, title, etc.).
-  **Feature encoding** into a fixed “taste space” (1–5 scores on multiple dimensions).
-  **Persona similarity engine** with weighted features and a 0–100 match score.
-  **Interactive Streamlit UI** for uploading artworks and visualising matches.
-  **LLM-agnostic design**: currently uses Gemini 3 Pro via the OpenAI-compatible API, but can be adapted to other models.

---

## 3. Architecture

**High-level pipeline:**

1. **Input**  
   - User uploads an image containing the artwork and its label (artist, title, etc.).

2. **Step 1 – Artwork description (LLM, vision)**  
   - The app sends the image to a **multimodal LLM**.  
   - The LLM extracts a structured JSON description:
     - artist, title, year, medium  
     - composition, subject, themes, mood  
     - complexity and conceptuality (1–5)

3. **Step 2 – Feature encoding (LLM, text)**  
   - A second prompt asks the LLM to map the description into a **fixed feature space**:
     - `TO_*` → time orientation (classic/modern/postwar/contemporary/ultra-contemporary)  
     - `MA_*` → medium affinity (painting, photo, sculpture, digital, etc.)  
     - `FS_*` → formal style (figuration, abstraction, minimal/maximal, graphic, raw/polished)  
     - `TH_*` → themes (identity, heritage, tech, ecology, political, spiritual, intimate)  
     - `RISK` → risk/experimental level  
     - `DP_*` → display preference (home vs. institution)  
     - `CA_*` → colour aesthetics (bright/muted/dark, cool/warm)  

   - Each feature is an integer **1–5**.

4. **Step 3 – Persona matching (Python)**  
   - Each persona has a predefined taste profile in the same feature space (1–5).
   - The app computes a **weighted similarity score** between artwork and persona:
     - normalises scores to [0, 1]
     - applies dimension-specific weights (e.g. themes > medium)
     - outputs a **0–100** match score per persona.
   - Personas are sorted and the **top-k** are shown in the UI.

---

## 4. Personas

In this public version, the personas are:

- **synthetic**,  
- **anonymised**,  
- designed only to demonstrate how the matching engine works.

Example labels:

- `Persona A – Digital Affluent` (`P1`)
- `Persona B – Tech/Finance Hybrid` (`P2`)
- `Persona C – Lifestyle-Oriented Collector` (`P3`)
- …
- `Persona H – Digital-Native Collector` (`P8`)

Each persona has a vector of 1–5 scores across the same feature space as the artworks.

---

## 5. Tech Stack

- **Python**
- **Streamlit** – UI and interaction
- **Gemini 3 Pro** via the **OpenAI-compatible API**:
  - base URL: `https://generativelanguage.googleapis.com/v1beta/openai`
- **Pillow** – image handling

---

## 6. Getting Started

### 6.1. Requirements

- Python 3.9+
- A **Gemini API key** from Google AI Studio

Install dependencies:


`pip install -r requirements.txt`

or simply:

`pip install streamlit openai pillow`

### 6.2. Run the app locally

streamlit run streamlit_app.py

Then open the local URL shown in the terminal (typically http://localhost:8501).

In the sidebar of the app:

- Paste your Gemini API key in the appropriate field.
- Make sure the model name is set to something like:
  - gemini-3-pro-image-preview (for multimodal usage), or
  - gemini-3-pro (for text-only parts).

