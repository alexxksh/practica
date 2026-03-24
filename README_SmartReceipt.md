# SmartReceipt

SmartReceipt is a web application for **analyzing prices from shopping receipts** and helping users identify better deals and potential savings.

The project allows users to upload a receipt image or manually enter products, then view product lists, price analysis, recommendations, and visual statistics in a dashboard.

## Project goal

The purpose of this project is to:

- collect receipt data
- extract products and prices
- compare prices between stores
- identify cheaper options
- display the results in a clear dashboard

This project was built as a practical academic prototype focused on **receipt analysis, OCR integration, and spending optimization**.

---

## Main features

- Upload receipt image
- Manual product entry
- Product list display
- Price analysis between stores
- Savings recommendations
- Visual dashboard with charts and statistics

---

## Tech stack

### Frontend

- **Next.js**
- **React**
- **TypeScript**
- **Tailwind CSS**
- **Radix UI**
- **Recharts**

### Backend

- **Node.js**
- **Express.js**
- **Multer** for file upload
- **SQLite** for local database storage
- **Tesseract OCR** for receipt text extraction

> Note: The frontend is already structured and ready for backend integration. In the current project stage, some frontend flows may still use mock/demo data until the API is fully connected.

---

## Project structure

```bash
SmartReceipt/
├── frontend/
│   ├── app/
│   ├── components/
│   ├── lib/
│   ├── public/
│   └── styles/
│
├── backend/
│   ├── api/
│   ├── database/
│   ├── receipt_processing/
│   └── uploads/
│
└── documentation/
```

---

## Frontend pages

The frontend contains the following main pages:

- **Dashboard** – overview of receipts, savings, expensive products, charts
- **Upload Receipt** – upload image or enter products manually
- **Products** – searchable and filterable product table
- **Analysis** – price comparison and trends
- **Recommendations** – suggested cheaper buying options

---

## How it works

1. The user uploads a receipt image or enters product data manually.
2. The backend receives the file.
3. OCR extracts text from the receipt.
4. Products, prices, quantities, store, and date are processed.
5. The data is saved in the database.
6. The frontend fetches and displays the results.
7. The user can inspect charts, comparisons, and savings recommendations.

---

## Database model

A simple relational structure can be used:

### `Stores`
- `id`
- `name`

### `Receipts`
- `id`
- `store_id`
- `date`

### `Products`
- `id`
- `name`

### `ReceiptItems`
- `receipt_id`
- `product_id`
- `price`
- `quantity`

---

## Installation and setup

## 1. Clone the repository

```bash
git clone https://github.com/your-username/smartreceipt.git
cd smartreceipt
```

## 2. Frontend setup

Go to the frontend folder and install dependencies:

```bash
cd frontend
npm install
```

Run the development server:

```bash
npm run dev
```

The frontend should start locally on:

```bash
http://localhost:3000
```

---

## 3. Backend setup

Go to the backend folder and install dependencies:

```bash
cd backend
npm install
```

Run the backend server:

```bash
npm start
```

If the project uses a development script:

```bash
npm run dev
```

The backend will usually run on something like:

```bash
http://localhost:5000
```

---

## 4. Environment variables

If needed, create a `.env` file in the backend folder:

```env
PORT=5000
DB_PATH=./database/smartreceipt.db
UPLOAD_DIR=./uploads
```

You can also add OCR-related settings if required by your implementation.

---

## API overview

Example backend endpoints:

```http
POST /api/receipts/upload
GET  /api/products
GET  /api/analysis
GET  /api/recommendations
```

These endpoints can be used by the frontend to upload receipts and fetch processed data.

---

## Scripts

### Frontend

```bash
npm run dev
npm run build
npm run start
npm run lint
```

### Backend

```bash
npm start
npm run dev
```

---

## Current status

- Frontend UI is implemented with a modern dashboard structure
- Upload flow exists in the interface
- Product, analysis, and recommendation pages are present
- Backend is designed for receipt upload, OCR processing, and local storage
- Full frontend-backend integration may still need final API wiring depending on the project version

---

## Possible future improvements

- Better OCR accuracy
- Product name normalization
- Automatic matching of similar products across stores
- Inflation or price trend tracking
- Mobile version
- Authentication and user accounts
- Cloud database support

---

## Demo scenario

A basic usage scenario:

1. Upload a receipt image
2. Extract products automatically
3. Save the extracted data
4. Compare prices between stores
5. Display savings suggestions in the dashboard

---

## Authors

Developed as part of an academic practical project.

Example role split:

-  – Backend, database, OCR, API
-  – Frontend, dashboard, UI/UX

---

## License

This project is for educational purposes.

