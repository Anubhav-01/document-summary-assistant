# Document Summary Assistant Setup Script

# --- Folders ---
Write-Host "Creating project structure..."
mkdir document-summary-assistant -Force
cd document-summary-assistant
mkdir backend frontend

# --- Backend Setup ---
Write-Host "Setting up backend..."
cd backend
npm init -y
npm install express cors multer pdf-parse tesseract.js dotenv axios supabase-js
npm install --save-dev nodemon

mkdir routes services uploads


# --- Frontend Setup ---
Write-Host "Setting up frontend..."
cd frontend
npx create-react-app@latest . --use-npm
npm install axios

mkdir src\components

Write-Host "Setup complete! Run backend with 'npm run dev' in backend folder and frontend with 'npm start' in frontend folder."


### PROJECT STRUCTURE

document-summary-assistant/
├── backend/
│   ├── routes/
│   │   ├── upload.js
│   │   └── summarize.js
│   ├── services/
│   │   ├── ocr.js
│   │   └── pdfParser.js
│   ├── uploads/             # Temporary file storage
│   ├── app.js
│   ├── package.json
│   └── .env
│
└── frontend/
    ├── src/
    │   ├── components/
    │   │   ├── UploadComponent.jsx
    │   │   ├── ExtractedTextViewer.jsx
    │   │   └── SummaryViewer.jsx
    │   ├── App.jsx
    │   └── index.js
    ├── package.json
    └── tailwind.config.js
