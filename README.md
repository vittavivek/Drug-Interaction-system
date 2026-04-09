# Drug Interaction Identifier

## Overview
The Drug Interaction Identifier is a full-stack web application designed to detect and summarize interactions between two medications. Users can upload images of two different medicine tablets. The system extracts text using Optical Character Recognition (OCR), identifies the specific drugs, queries internal and external databases (like OpenFDA) for interactions, and utilizes Google's Generative AI (Gemini) to generate a patient-friendly summary. Users can optionally provide personal health details to receive personalized interaction summaries tailored to their conditions.

## Tech Stack
- **Frontend**: HTML, CSS, Vanilla JavaScript
- **Backend**: Node.js, Express.js
- **Database**: PostgreSQL (for caching/matching drug names and interactions)
- **OCR Processing**: Python, EasyOCR
- **External APIs**: OpenFDA API, Google Gemini Flash API (`@google/generative-ai`)
- **Other Tools**: Multer (File uploads), Axios 

## Project Workflow
1. **File Upload**: The user uploads two images of tablets through the web interface.
2. **Endpoint Trigger**: Images are sent via a POST request to the `/upload` endpoint, handled by `multer`.
3. **Information Extraction (OCR)**: `ocrController.js` creates a child process executing `ocr_script.py` using EasyOCR to extract the text from both images.
4. **Drug Recognition**: `drugExtractor.js` searches the internal Postgres Database for matching drug names from the extracted text.
5. **Interaction Lookup**: The extracted drugs are queried against OpenFDA (`utils/openfda.js`) and the internal DB (`utils/drugInteractionsDb.js`) to fetch known interaction data between them.
6. **AI Summarization**: `summarizer.js` calls the Gemini AI model, passing the drug descriptions, database/API interaction records, and optionally patient health details, to generate a clinically accurate but easy-to-read and personalized summary (max 3 sentences).
7. **Response Delivery**: The AI-generated summary is returned in a JSON response to the frontend to be displayed to the user.

## Installation & Setup

1. **Clone the repository and navigate into the project root**
2. **Install Node.js dependencies**:
   ```bash
   npm install
   ```
3. **Install Python dependencies**:
   Ensure you have Python installed, then run:
   ```bash
   pip install easyocr
   ```
4. **Environment Variables**:
   Create a `.env` file in the root directory:
   ```env
   GEMINI_API_KEY=your_gemini_api_key
   DATABASE_URL=your_postgres_connection_string
   ```
   *(Alternatively, configure `PGHOST`, `PGPORT`, `PGUSER`, `PGPASSWORD`, `PGDATABASE`)*
5. **Set up PostgreSQL database** with the necessary tables (`drugs` and `drug_interactions`).
6. **Start the server**:
   ```bash
   npm start
   ```
7. **Access the application**:
   Open a browser and navigate to `http://localhost:3000`.
