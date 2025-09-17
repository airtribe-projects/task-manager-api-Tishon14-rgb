This project was created as per the rquirement for creating and managing different API's. 
This project has the content of two movies and different operations like delete, create, modify and adding a new movie was done. 
Postman was used to call the APIs, different functions like GET, POST, DELETE were used from postman. 
API end points and how to test:
1. GET /
Description: Basic test endpoint.
2. GET /api/movies
Description: Returns the list of all movies.
3. POST /api/movies
Description: Add a new movie.
4. POST /api/movies/:id
Description: Update a movie by ID.
How to Test the API:
1. Run the server
node app.js
Server runs on http://localhost:3000
2. Test using a browser or curl
http://localhost:3000/ → should show Hello World from Airtribe
http://localhost:3000/api/movies → should return movies array
3. Test using Postman or VS Code REST Client
GET request to http://localhost:3000/api/movies → gets all movies
POST request to http://localhost:3000/api/movies with raw JSON body → adds a movie
POST request to http://localhost:3000/api/movies/2 with raw JSON body → updates movie with id 2
Setup Instructions:
# 🎬 Movies API (Express.js)
A simple REST API built with **Node.js** and **Express.js** to manage movies.  
---
## 🚀 Setup Instructions
### 1. Prerequisites
- [Node.js](https://nodejs.org/) (LTS version recommended)  
- [Visual Studio Code](https://code.visualstudio.com/)  
- (Optional) [Postman](https://www.postman.com/) for API testing  
Verify installation:
```bash
node -v
npm -v
