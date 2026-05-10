# Blog Assignment - IMY210

A blog website built with NuxtJS and Strapi.

## Setup Instructions

### softwares
- Node.js v20+
- Docker Desktop
- npm

### Running with Docker

**Backend (Strapi):**
```bash
cd backend
docker build -t blog-backend .
docker run -p 1337:1337 blog-backend
```

**Frontend (NuxtJS):**
```bash
cd blog-assignment/frontend
docker build -t blog-frontend .
docker run -p 3000:3000 blog-frontend
```

### Running without Docker

**Backend:**
```bash
cd backend
npm install
npm run develop
```

**Frontend:**
```bash
cd blog-assignment/frontend
npm install
npm run dev
```

## Pages
- **/** — Homepage with all blog posts and category filter
- **/search** — Search posts by title or author
- **/posts/:id** — Single blog post page

## GitHub
https://github.com/JayJAY-stack777/asssignment_3