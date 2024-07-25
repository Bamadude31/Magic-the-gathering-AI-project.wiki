Welcome to the Magic-the-gathering-AI-project wiki!

Great! Here's a step-by-step guide to help you create an app using React, Node.js, Docker, Knex.js, the Scryfall API, and a Large Language Model (LLM) to generate Magic: The Gathering decks:

### 1. **Set Up Your Project Structure**
Create a new directory for your project and set up the following structure:
```
my-mtg-app/
├── backend/
│   ├── Dockerfile
│   ├── knexfile.js
│   ├── package.json
│   ├── server.js
│   └── migrations/
├── frontend/
│   ├── Dockerfile
│   ├── package.json
│   ├── public/
│   └── src/
├── docker-compose.yml
└── README.md
```

### 2. **Backend Setup (Node.js + Express + Knex.js)**
#### a. **Initialize the Backend**
Navigate to the `backend` directory and initialize a Node.js project:
```bash
cd backend
npm init -y
npm install express knex pg
```

#### b. **Set Up Knex.js**
Create a `knexfile.js` for database configuration:
```javascript
module.exports = {
  development: {
    client: 'pg',
    connection: {
      host: 'localhost',
      user: 'your_db_user',
      password: 'your_db_password',
      database: 'your_db_name'
    },
    migrations: {
      directory: './migrations'
    }
  }
};
```

#### c. **Create Express Server**
Create a `server.js` file:
```javascript
const express = require('express');
const knex = require('knex')(require('./knexfile').development);
const app = express();

app.use(express.json());

app.get('/cards/:name', async (req, res) => {
  const { name } = req.params;
  const response = await fetch(`https://api.scryfall.com/cards/search?q=${name}`);
  const data = await response.json();
  res.json(data);
});

app.listen(3001, () => {
  console.log('Server is running on port 3001');
});
```

### 3. **Frontend Setup (React)**
#### a. **Initialize the Frontend**
Navigate to the `frontend` directory and create a React app:
```bash
cd ../frontend
npx create-react-app .
```

#### b. **Create Components**
Create a component to search for cards and display results:
```javascript
import React, { useState } from 'react';

function CardSearch() {
  const [query, setQuery] = useState('');
  const [cards, setCards] = useState([]);

  const searchCards = async () => {
    const response = await fetch(`http://localhost:3001/cards/${query}`);
    const data = await response.json();
    setCards(data.data);
  };

  return (
    <div>
      <input value={query} onChange={(e) => setQuery(e.target.value)} />
      <button onClick={searchCards}>Search</button>
      <ul>
        {cards.map(card => (
          <li key={card.id}>{card.name}</li>
        ))}
      </ul>
    </div>
  );
}

export default CardSearch;
```

### 4. **Dockerize the Application**
#### a. **Backend Dockerfile**
Create a `Dockerfile` in the `backend` directory:
```dockerfile
FROM node:14
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
EXPOSE 3001
CMD ["node", "server.js"]
```

#### b. **Frontend Dockerfile**
Create a `Dockerfile` in the `frontend` directory:
```dockerfile
FROM node:14
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
EXPOSE 3000
CMD ["npm", "start"]
```

#### c. **Docker Compose**
Create a `docker-compose.yml` file in the root directory:
```yaml
version: '3'
services:
  backend:
    build: ./backend
    ports:
      - "3001:3001"
  frontend:
    build: ./frontend
    ports:
      - "3000:3000"
    depends_on:
      - backend
```

### 5. **Integrate LLM for Deck Suggestions**
You can use an LLM like OpenAI's GPT-4 to suggest cards. Here's an example of how to integrate it into your backend:

#### a. **Install OpenAI SDK**
```bash
npm install openai
```

#### b. **Update `server.js`**
```javascript
const openai = require('openai');
openai.apiKey = 'your-api-key';

app.post('/suggest-deck', async (req, res) => {
  const { query } = req.body;
  const response = await openai.Completion.create({
    engine: 'text-davinci-003',
    prompt: `Suggest Magic: The Gathering cards for: ${query}`,
    max_tokens: 100
  });
  res.json(response.choices[0].text.trim());
});
```

### 6. **Run Your Application**
Start your application using Docker Compose:
```bash
docker-compose up
```

This setup will allow you to build a full-stack application that uses the Scryfall API and an LLM to help generate Magic: The Gathering decks. Let me know if you need more details on any specific part!

Source: Conversation with Copilot, 7/24/2024
(1) How to Dockerize a React Application – A Step by Step Tutorial. https://www.freecodecamp.org/news/how-to-dockerize-a-react-application/.
(2) How to Deploy a Multi-Container React.js and Node.js Application With .... https://dev.to/bravinsimiyu/how-to-deploy-a-multi-container-reactjs-and-nodejs-application-with-docker-compose-334h.
(3) Getting Started | Create React App. https://create-react-app.dev/docs/getting-started/.