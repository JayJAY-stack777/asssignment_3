# Reflection - IMY210 Assignment 3

**Name:** Junior Ntsika Tshuma
**Student Number:** u25571258

## GitHub Repository
https://github.com/JayJAY-stack777/asssignment_3

## Setup Commands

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

## Reflection

Setting up Strapi was not that difficult. Creating content types and adding blog posts was straightforward and I got it
working quickly.The coding part was more challenging. I struggled with getting NuxtJS to fetch and display data correctly 
from the Strapi API. I also had trouble with the folder structure in NuxtJS as files needed to be in very specific places to work 
properly.Docker was the most frustrating part. I had to restart my PC every time before Docker Desktop would start. The builds also 
took a very long time. Despite this I managed to get both containers running successfully.Overall I learned a lot about how a frontend
 and backend can work separately and communicate through an API.