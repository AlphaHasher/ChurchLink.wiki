# 📂 Folder Structure
```/src
  └── components
      └── AdminDashboard
          └── WebBuilder
              ├── EditPage.tsx
              ├── PageList.tsx 
              ├── AddPage.tsx
              └── sections/ --more Section will be added here
                  ├── HeroSection.tsx
                  ├── ServiceTimesSection.tsx
                  ├── ContactInfoSection.tsx
                  ├── MapSection.tsx
                  └── MenuSection.tsx
```

# ⚙️ Backend (FastAPI)
* /api/pages for CRUD operations
* MongoDB used for storing page and section content
* Supports visibility toggling and slug validation
* visible: false pages route to /in-construction

# 🔧 Frontend Features
* Real-time editing with live preview
* Fully dynamic layout editor per page
* Supports these section modules: Hero Section (with background image + dual button), Service Times, Contact Info (optional items + icons), Map Embed, Menu/Grid layout with links

# ✨ Editing Mode
## EditPage allows section manipulation: 
* Add new section with default content
* Inline content editing
* Toggle Preview/Edit per section
* Reorder via @dnd-kit
* Delete section with confirmation

* Changes are saved to MongoDB

# 🚫 Hidden & Missing Pages
* Pages with visible: false → show In Construction page
* Pages not found → show 404 Not Found

# 🔄 MongoDB Import/Export

* To export:
```bash
mongodump --uri="mongodb://localhost:27017" --db=SSBC_DB --collection=pages --out=./backup
```

* To import:
```bash
mongorestore --uri="mongodb://localhost:27017" --db=SSBC_DB ./backup/SSBC_DB/pages.bson
```

Make sure [MongoDB Database Tools](https://www.mongodb.com/try/download/database-tools) are installed.

# 🧪 Local Setup
```
npm install
npm run dev
uvicorn main:app --reload --port 8000
```

* Make sure .env has your GOOGLE_MAP_API_KEY if using MapSection.
## For API Setup: Enable Maps Embed API:
*  Go to Google Console
*  Navigate to APIs & Services → Library
*  Search for Maps Embed API
*  Click it, then click Enable


