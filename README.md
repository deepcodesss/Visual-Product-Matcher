# Visual Product Matcher

A web application that helps users find visually similar products based on uploaded images. Built as a technical assessment for a Software Engineer position, this project demonstrates problem-solving skills, code quality, and working functionality using modern web technologies.

---

## 👤 Developer

- **Name:** Rajdeep Mishra  
- **GitHub:** [deepcodesss](https://github.com/deepcodesss)  
- **Email:** [mrajdeep952@email.com](mailto:mrajdeep952@email.com)

---

## 🚀 Live Demo & Source
- **Live Demo:** [🌐 View Application](#)  
- **Source Code:** [📁 GitHub Repository](https://github.com/deepcodesss/Visual-Product-Matcher)

---

## ✨ Features
- **Image Upload**  
  - Drag & drop file upload  
  - Direct image URL input  
  - Supports JPEG, PNG, WebP  

- **Search Interface**  
  - Displays uploaded image and visually similar results  
  - Shows product metadata (name, category, brand, tags, colors)  
  - Filtering by similarity score and category  

- **Product Database**  
  - 50+ sample products with metadata  
  - Basic fields: name, category, description, brand, color  

- **User Experience**  
  - Responsive, mobile-first design  
  - Loading states and error feedback  

---

## 🏗️ Technical Stack
- **Frontend:** Next.js 13, TypeScript, Tailwind CSS, Framer Motion  
- **Backend:** MongoDB (Mongoose ODM), Next.js API Routes  
- **AI Integration (Optional):** Google Gemini AI for image metadata extraction  

---

## 📁 Project Structure

```
visual-product-matcher/
│
├── public/                  # Static assets (images, icons, etc.)
├── src/
│   ├── components/          # Reusable React components (UI, forms, cards)
│   ├── pages/               # Next.js pages (API routes & frontend)
│   ├── lib/                 # Utility functions, helpers, and API clients
│   ├── models/              # Mongoose models for MongoDB
│   ├── styles/              # Tailwind CSS and global styles
│   └── types/               # TypeScript type definitions
│
├── .env.example             # Example environment variables
├── package.json             # Project metadata and dependencies
├── tailwind.config.js       # Tailwind CSS configuration
├── next.config.js           # Next.js configuration
├── README.md                # Project documentation
└── ...
```

---

## 💡 Approach
Uploaded images (via file or URL) are analyzed to extract metadata (category, tags, color). This metadata is matched against a MongoDB product database using a similarity scoring system. The stack leverages Next.js API routes for scalability and indexed queries for performance. The UI is built to be responsive and user-friendly, with error handling and smooth loading states.

---

## 📋 Assignment Compliance
- ✅ Image upload (file & URL)  
- ✅ Search interface with filtering  
- ✅ Product database (50+ items)  
- ✅ Free hosting (Render)  
- ✅ Mobile responsive design  
- ✅ Clean, production-quality code  
- ✅ Error handling & loading states  
- ✅ Documentation  

---

## 🚀 Getting Started

**Prerequisites**  
- Node.js 18+  
- MongoDB instance  
- (Optional) Google Gemini AI API key  

**Setup**  
```bash
git clone https://github.com/deepcodesss/Visual-Product-Matcher
cd Visual-Product-Matcher
npm install
cp .env.example .env.local
```

1. **Configure Environment Variables:**  
   Edit `.env.local` with your MongoDB URI and (optionally) Gemini AI API key.

2. **Run the Development Server:**  
   ```bash
   npm run dev
   ```
   Open [http://localhost:3000](http://localhost:3000) to view the app.

---

## 🛠️ Scripts

- `npm run dev` – Start development server
- `npm run build` – Build for production
- `npm start` – Start production server

---

## 🗄️ Environment Variables

Copy `.env.example` to `.env.local` and fill in:

```
MONGODB_URI=your_mongodb_connection_string
GEMINI_API_KEY=your_google_gemini_api_key # (optional)
```

---

## 📦 Deployment

- **Free Hosting:** [Render](https://render.com/) or [Vercel](https://vercel.com/)
- Configure environment variables in your hosting dashboard.

---

## 📚 License

This project is licensed under the MIT License.

---

## 🙏 Acknowledgements

- [Next.js](https://nextjs.org/)
- [Tailwind CSS](https://tailwindcss.com/)
- [MongoDB](https://www.mongodb.com/)
- [Google Gemini AI](https://ai.google.dev/gemini-api) (optional)

---

**Developed by Rajdeep Mishra**
