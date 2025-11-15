AI-powered recipe suggestion application based on ingredients & dietary preferences

The Smart Recipe Generator is a full-stack recipe discovery application that helps users find the best recipes based on ingredients they already have. Users can manually add ingredients or upload food images for automatic ingredient recognition. The system then generates recipe options with cooking steps, nutritional details, and customization filters.

This project implements a real-world software engineering structure including authentication, database integration, responsive UI, error handling, and scalable API design.

🚀 Features
🔍 Ingredient Input

Add ingredients manually

Upload ingredient images (AI-based ingredient recognition)

🍲 Recipe Generation

Suggest recipes that match available ingredients

Detailed step-by-step instructions

Nutritional details (calories, protein, carbs, fats)

Ingredient substitution recommendations

Multiple recipe variations

⚙️ Filters & Personalization

Cooking time

Difficulty level

Dietary preferences

Vegetarian

Vegan

Gluten-free

Low-carb

High-protein

Adjust recipe servings

Save favorite recipes

Rate recipes

Personalized recipe suggestions based on user history

📚 Recipe Database

Minimum 20+ curated recipes

Each includes ingredients, steps, cuisine type, nutrition, and tags

🧩 Tech Stack
Frontend

React / Next.js

Tailwind CSS

Axios

Responsive layout (mobile-first)

Backend

Node.js

MongoDB + Mongoose

REST API for recipes, ratings, users & preferences

AI Integration (image recognition + text generation)

Other

Authentication (NextAuth)

Deployment: Vercel / Netlify

Cloud storage support (optional)

🛠️ Installation & Setup
1️⃣ Clone the project
git clone https://github.com/mohankumaryaka/smart-recipe-generator
cd smart-recipe-generator

2️⃣ Install dependencies
npm install

3️⃣ Create .env.local
MONGO_URI=your-mongo-uri
OPENAI_API_KEY=your-key
NEXTAUTH_SECRET=your-secret
NEXTAUTH_URL=http://localhost:3000

4️⃣ Run the development server
npm run dev


App runs at:
👉 http://localhost:3000

📸 Screenshots

(Add your app screenshots here for a more polished README)

📌 Project Objectives

Build an AI-powered recipe discovery system

Implement image-based ingredient recognition

Provide a clean, modern, mobile-responsive UI

Implement best practices like loading states & error handling

Mimic real-world engineering patterns within 8 hours

📧 Contact

Developer: Mohan Kumar
For queries, reach out via GitHub issues.
