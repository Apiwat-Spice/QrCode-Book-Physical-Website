# 📚 QrCode Book Physical — Website (Admin & Publisher Portal)

A full-stack Node.js, Express, and MongoDB web portal that lets publishers, librarians, and administrators upload digital editions of physical books, generate unique QR codes and barcodes for print, and manage reader access.

> **Built as part of 01418371 – Project Management and Digital Startup** *(forked from [kongkriad/web-book_start-up](https://github.com/kongkriad/web-book_start-up))*.
>
> ### 🔗 One System, Two Platforms
> This project is part of a **Physical-to-Digital Book Ecosystem** sharing the same **MongoDB** database and **Cloudinary** storage:
>
> | Repository | Platform | What It Is About |
> | :--- | :--- | :--- |
> | [**QrCode-Book-Physical-Website**](https://github.com/Apiwat-Spice/QrCode-Book-Physical-Website) *(this repo)* | Web Portal (Express + HTML/CSS/JS) | **For Admins & Librarians**: Upload books (cover + PDF), generate redeemable **Book Codes**, render printable **QR codes & barcodes**, view redemption analytics, manage app users/librarians, and revoke codes. |
> | [**QrCode-Book-Physical-MobileApp**](https://github.com/Apiwat-Spice/QrCode-Book-Physical-MobileApp) | Mobile App (React Native / Expo + Express API) | **For Readers**: Register with Email OTP, scan the QR code (or enter the code) from a physical book to unlock its digital copy, search their personal library, and read books in-app. |

---

## ✨ Features / Why Use It

Instead of distributing unprotected PDFs, publishers can attach unique, trackable QR codes or barcodes to physical books—giving buyers seamless digital access on mobile while keeping full administrative control on the web.

- **Book & Media Management**: Create, update, preview, and delete books with cover images and PDF files uploaded directly to **Cloudinary** via `multer`.
- **Book Code, QR & Barcode Generation**: Generate unique redeemable codes per book and produce downloadable **QR codes** (`qrcode`) and **barcodes** (`bwip-js` / `jsbarcode`) ready for printing in physical copies.
- **Role-Based Access Control (Admin & Librarian)**: Session-based authentication (`express-session` + `connect-mongo`) with separate permissions for librarians (managing their own books/codes) and admins (managing all users, app accounts, and settings).
- **Redemption Tracking & Access Revocation**: Monitor which mobile app users have redeemed codes (`/api/books/redeemed`), inspect analytics on the dashboard (Chart.js), delete mobile app users, or revoke a redeemed book code (`/api/books/revoke/:id`).
- **App Download Link Configuration**: Admins can publish and update Android/iOS mobile app download links served via `/api/settings/download-links`.
- **Multi-Theme UI & Audit Logging**: Switch between multiple frontend themes (`modern`, `retro`, `swiss`, `y2k`) with server activity logged to MongoDB via `winston` and `winston-mongodb`.

---

## 🚀 Getting Started

### Prerequisites

- **Node.js** v18+ and **npm**
- A **MongoDB** database (local or MongoDB Atlas) — use the same `MONGO_URI` as [QrCode-Book-Physical-MobileApp](https://github.com/Apiwat-Spice/QrCode-Book-Physical-MobileApp) so generated codes can be redeemed on mobile
- A **Cloudinary** account (for storing book covers, PDFs, QR codes, and barcodes)

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/Apiwat-Spice/QrCode-Book-Physical-Website.git
   cd QrCode-Book-Physical-Website
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Configure environment variables**
   Create a `.env` file in the project root:
   ```env
   MONGO_URI=your_mongodb_connection_string
   CLOUDINARY_NAME=your_cloudinary_cloud_name
   CLOUDINARY_API_KEY=your_cloudinary_api_key
   CLOUDINARY_API_SECRET=your_cloudinary_api_secret
   ```

4. **Start the server**
   ```bash
   npm run dev
   # Or run without nodemon:
   npm start
   ```
   The web portal runs at `http://localhost:2000`.

---

## 💡 Usage

### Example: Creating a Book Code & Generating a Printable QR Code

After logging in via `http://localhost:2000/login.html` (or `POST /api/auth/login` with cookie session), an admin or book-owning librarian can generate a redeemable code and its QR image:

**Input (Generate Book Code & QR via API):**
```bash
# 1. Create a book code for an existing bookId
curl -X POST http://localhost:2000/api/books/createcode \
  -H "Content-Type: application/json" \
  -b cookies.txt \
  -d '{ "bookId": "67c1a2b3c4d5e6f7a8b9c0d1" }'

# 2. Generate a QR code image for the created codeId
curl -X POST http://localhost:2000/api/books/bookcodes/<CODE_ID>/qrcode \
  -b cookies.txt
```

**Output:**
- Returns the generated `BookCode` record and uploads a printable QR code image to Cloudinary.
- Once printed in a physical book, any reader can scan that QR code in [**QrCode-Book-Physical-MobileApp**](https://github.com/Apiwat-Spice/QrCode-Book-Physical-MobileApp) to claim the e-book into their personal library, and the redemption immediately appears under `/manage-users` and `GET /api/books/redeemed`.

### Key Web Pages

| Path | Access | Purpose |
| :--- | :--- | :--- |
| `/` | Public | Landing page & mobile app download links |
| `/library` | Authenticated | Browse and manage uploaded books |
| `/addbook` | Authenticated | Upload a new book (cover + PDF) |
| `/createCode` | Authenticated | Generate book codes, QR codes, and barcodes |
| `/manage-users` | Admin Only | View/delete mobile app users and revoke redeemed codes |
| `/all-users` | Admin Only | Manage librarian & admin accounts |

---

## ⚙️ Configuration

| Variable / Setting | Required | Default | Description |
| :--- | :---: | :--- | :--- |
| `MONGO_URI` | Yes | — | MongoDB connection string shared with the mobile app backend (also stores Express sessions and Winston logs) |
| `CLOUDINARY_NAME` | Yes | — | Cloudinary cloud name for book covers, PDFs, QR images, and barcodes |
| `CLOUDINARY_API_KEY` | Yes | — | Cloudinary API key |
| `CLOUDINARY_API_SECRET` | Yes | — | Cloudinary API secret |
| Server Port (`server.js`) | — | `2000` | HTTP port and CORS origin (`http://localhost:2000`) |

---

## 🤝 Contributing & License

### Contributing

1. Fork this repository.
2. Create a feature branch: `git checkout -b feat/your-feature`.
3. Commit your changes: `git commit -m "feat: describe your change"`.
4. Push to your branch and open a Pull Request.

Because `Book`, `BookCode`, and `UserForapp` collections are shared with [QrCode-Book-Physical-MobileApp](https://github.com/Apiwat-Spice/QrCode-Book-Physical-MobileApp), keep Mongoose schema updates compatible across both repositories.

### License

Licensed under the **ISC License** (as specified in `package.json`).
