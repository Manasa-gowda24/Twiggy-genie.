# ✨ Twiggy Genie – AI-Powered Food Discovery & Ordering Assistant
https://twiggygenie-topaz.vercel.app/

Twiggy Genie is an AI-powered food discovery and ordering assistant designed to make finding and ordering food easier through natural language conversations.

Powered by Google Gemini AI, Twiggy Genie understands user preferences and helps users discover restaurants, explore menus, receive personalised food recommendations and manage their food orders.

Instead of manually browsing multiple restaurant menus, users can simply chat with Twiggy Genie and describe what they want.

## 🚀 Key Features

- **AI-Powered Food Assistant:** Understands natural language food requests.
- **Smart Restaurant Discovery:** Helps users find restaurants based on their preferences.
- **Food Recommendations:** Suggests dishes based on budget and food preferences.
- **Dietary Preferences:** Supports vegetarian, Jain, eggetarian and non-vegetarian choices.
- **Allergen Filtering:** Helps identify and filter dishes based on allergens.
- **Menu Exploration:** Provides access to restaurant dishes and menu information.
- **Smart Cart Management:** Supports adding food items and managing cart details.
- **Order Management:** Supports order preview and confirmation.
- **Order Tracking:** Allows users to check order status.
- **User Authentication:** Includes signup and login functionality.

## 💻 Technology Stack

### Programming Languages
- TypeScript
- JavaScript
- SQL
- HTML
- CSS

### Frontend
- Next.js
- React.js

### Backend
- Node.js
- Next.js API Routes

### Artificial Intelligence
- Google Gemini AI
- MCP (Model Context Protocol)

### Database
- PostgreSQL
- Neon Serverless Database

### Development Tools
- Visual Studio Code
- Git
- GitHub
- npm

## 🧠 How Twiggy Genie Works

1. The user enters a food-related request through the chat interface.
2. Gemini AI understands the user's intent.
3. The application connects to restaurant and dish data.
4. Relevant restaurants and dishes are retrieved.
5. The AI provides suitable recommendations.
6. Users can add selected dishes to their cart.
7. Users can preview and confirm their orders.
8. The application helps users track their orders.

## 🗄️ Database Design

Twiggy Genie uses PostgreSQL with the following tables:

| Table | Purpose |
|---|---|
| users | Stores user information |
| restaurants | Stores restaurant details |
| dishes | Stores food and menu information |
| cart_items | Manages cart items |
| orders | Stores order information |
| tokens | Handles authentication tokens |
| previews | Stores order previews |

Current dataset:
- 120 Restaurants
- Approximately 3,000 Dishes

## 📂 Project Structure

```text
twiggy-genie/
│
├── app/
│   ├── api/
│   ├── mcp/
│   ├── signup/
│   └── page.tsx
│
├── lib/
│   ├── auth.ts
│   ├── commerce.ts
│   ├── db.ts
│   ├── gemini.ts
│   └── rules.ts
│
├── public/
│
├── package.json
├── package-lock.json
└── README.md
```

## ⚙️ Installation and Setup

### Step 1: Clone the Repository

```bash
git clone YOUR_REPOSITORY_URL
```

### Step 2: Navigate to the Project

```bash
cd twiggy-genie
```

### Step 3: Install Dependencies

```bash
npm install
```

### Step 4: Configure Environment Variables

Create a `.env.local` file in the root directory.

```env
GEMINI_API_KEY=your_gemini_api_key
DATABASE_URL=your_neon_database_url
```

Never upload actual API keys or database credentials to GitHub.

### Step 5: Run the Application

```bash
npm run dev
```

Open:

```text
http://localhost:3000
```

## 🎯 Project Objective

The objective of Twiggy Genie is to improve the online food discovery and ordering experience using artificial intelligence.

It aims to reduce the effort involved in searching restaurant menus by providing a conversational, personalised and user-friendly food ordering experience.

## 🔮 Future Enhancements

- Online payment gateway integration.
- Real-time delivery tracking.
- Restaurant owner dashboard.
- Advanced AI-based recommendations.
- Customer reviews and ratings.
- Improved location-based restaurant discovery.
- Enhanced conversational ordering experience.

## 📌 Project Status

**Under Development**

Twiggy Genie is being developed as an AI-powered conversational food discovery and ordering platform.

## 👩‍💻 Author

Developed as an AI-based application project.
