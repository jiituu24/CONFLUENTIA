# Confluentia: Health Report Analysis & Insight Engine

**Confluentia** is a prototype web app designed for the Confluentia Hackathon. It automates the extraction, interpretation, and presentation of health report data to help users understand their medical test results quickly and clearly.

---

## 🚀 Features

- Upload health reports in **CSV / Excel / PDF** formats  
- Extract key biomarkers (e.g. Hemoglobin, Glucose, Cholesterol) from the uploaded reports  
- Normalize test names and units, detect abnormal results  
- Simple, clean UI to display results and actionable insights  

---

## 📁 Project Structure

```

CONFLUENTIA/
├── src/                  # Front-end code (React + TypeScript + UI components)
├── public/               # Static assets and index.html
├── components/           # Reusable UI components
├── styles/               # Global & utility styles (Tailwind CSS)
├── utils/                # Utility functions (parsing, normalization, etc.)
├── data-extract/         # Module handling data extraction logic
├── package.json          # npm dependencies and scripts
├── tsconfig.json         # TypeScript configuration
├── vite.config.ts        # Build / dev server configuration
└── README.md             # This file

````

---

## 🛠 Tech Stack

| Layer            | Tech / Tools                                |
|------------------|-----------------------------------------------|
| Front-end        | React, TypeScript, Vite                     |
| UI Framework     | Tailwind CSS, shadcn-ui                      |
| Data Extraction  | Python (pandas, PyMuPDF / PDF parsing), regex|
| Deployment       | (Optional) Vercel / Netlify / Lovable         |

---

## ⚙ Setup & Run Locally

1. **Clone the repository**
   ```bash
   git clone https://github.com/jiituu24/CONFLUENTIA.git
   cd CONFLUENTIA
````

2. **Install dependencies**
   Make sure you have Node.js and npm installed.

   ```bash
   npm install
   ```

3. **Start the dev server**

   ```bash
   npm run dev
   ```

4. Open your browser at `http://localhost:3000` (or another address printed by the terminal) to see the app.

---

## 🧾 Data Extraction Module (Backend / Python)

*(If separated or integrated via API)*

* Extracts data from uploaded reports:

  * Reads CSV / Excel via `pandas`
  * Parses text from PDF using `PyMuPDF` (or similar)
  * Uses regex + table detection to find test names & values
  * Normalizes units & test names (mapping common aliases)
  * Returns structured output (JSON / CSV) for front-end to display

---

## ✅ How to Use (User Flow)

1. Upload a health report file (CSV, Excel, or PDF).
2. The system parses and extracts relevant biomarkers.
3. The front-end displays:

   * A table of extracted tests, values, and units
   * Status of each (low / normal / high) based on reference ranges
   * Visual cues (color, icons) for abnormal values

---

## 📚 Reference Ranges & Knowledge Base

* Basic reference ranges used (for demo / prototype) are pulled from public sources (e.g. NIH, WHO, Mayo Clinic)
* Aliases for test names (e.g. `Hb → Hemoglobin`, `TSH`, `Vit D`) are configured in utils / mapper

---

## 🧪 Testing & Sample Data

* Include sample reports (CSV, PDF) in `/sample_data/` directory for testing
* Run tests (if implemented) for regex parsing, alias mapping, unit normalization

---

## 🔮 Roadmap / Next Steps

* Add more biomarkers and make reference ranges configurable per user (age/gender)
* Improve OCR capability for scanned reports
* Add visualization of trends over time (graphs)
* Integrate predictive insights (risk estimation)
* Build a backend / API to support multiple user accounts & data persistence

---

## 🧑‍💻 Contributors

* Team - 404 Solver

---

Thanks for checking out **Confluentia**! Feedback & PRs welcome.

---