# **Kisaan Sahayak 🌱**

**Kisaan Sahayak** is an AI-powered farming companion designed to help farmers access essential agricultural information through a unified platform. It combines AI-based plant disease detection, real-time weather forecasting, crop management, farming alerts, and a voice-enabled AI assistant.

The platform aims to make agricultural assistance more accessible through an intuitive interface supporting Hindi and English interactions.

## **✨ Features**

- **Farmer Dashboard:** Centralized dashboard displaying weather information, farming alerts, and agricultural recommendations.
- **Weather Forecasting:** Location-based weather updates, including temperature, humidity, wind speed, rainfall, and 7-day forecasts.
- **Crop Management:** Crop information, growing seasons, growth progress, sowing dates, expected harvest dates, and yield estimates.
- **Plant Disease Detection:** Upload plant images and receive AI-generated disease identification and treatment recommendations using OpenAI's vision capabilities.
- **AI Farming Assistant:** Interactive AI chatbot supporting agricultural queries with streaming responses.
- **Voice Assistant:** Voice-based interaction designed to help farmers ask agricultural questions in Hindi or English.
- **Alerts & Notifications:** Weather warnings, pest alerts, crop health notifications, and farming recommendations.
- **Farmer Authentication:** Secure authentication using Supabase Auth and JWT verification.
- **Farmer Onboarding:** Optional collection of farmer profiles, location details, and crop information.

## **🛠️ Tech Stack**

| Category           | Technologies                      |
| ------------------ | --------------------------------- |
| Frontend           | Next.js, React, TypeScript        |
| Styling            | Tailwind CSS, Shadcn UI, Radix UI |
| Backend            | Node.js, Express.js, TypeScript   |
| Authentication     | Supabase Auth, JWT                |
| Database           | Supabase                          |
| AI Integration     | OpenAI API, GPT-4o mini           |
| Voice AI           | OpenAI Agents SDK, Realtime API   |
| Weather API        | Tomorrow\.io                      |
| Data Visualization | Recharts                          |
| Animations         | Framer Motion                     |
| Icons              | Lucide React                      |

## **📁 Project Structure**

```
Agritech/
│
├── backend/
│   ├── Auth/
│   │   └── Authentication.ts
│   │
│   ├── Voice/
│   │   └── Openai.tsx
│   │
│   ├── database/
│   │   └── Connection.ts
│   │
│   ├── Start.ts
│   ├── package.json
│   └── tsconfig.json
│
└── frontend/
    ├── app/
    │   ├── alerts/
    │   ├── chatbot/
    │   ├── crops/
    │   ├── dashboard/
    │   ├── disease/
    │   ├── login/
    │   ├── onboarding/
    │   ├── register/
    │   ├── settings/
    │   ├── voice-assistant/
    │   ├── weather/
    │   ├── globals.css
    │   ├── layout.tsx
    │   └── page.tsx
    │
    ├── components/
    ├── hooks/
    ├── lib/
    ├── public/
    ├── package.json
    └── tsconfig.json
```

## **🚀 Getting Started**

### **Prerequisites**

- Node.js (LTS recommended)
- npm
- Supabase account
- OpenAI API key
- Tomorrow\.io API key

### **1. Clone the Repository**

```
git clone https://github.com/k-r-i-s-h-7/Agritech.git

cd Agritech
```

### **2. Backend Setup**

Navigate to the backend directory:

```
cd backend
npm install
```

Create a `.env` file in the backend directory:

```
OPENAI_KEY=your_openai_api_key

SUPABASE_URL=your_supabase_project_url

SUPABASE_KEY=your_supabase_anon_key

SUPABASE_JWT_SECRET=your_supabase_jwt_secret
```

Start the backend server:

```
npm run run
```

The backend runs at:

```
http://localhost:3000
```

### **3. Frontend Setup**

Open another terminal and navigate to the frontend directory:

```
cd frontend
npm install
```

Create a `.env.local` file:

```
NEXT_PUBLIC_SUPABASE_URL=your_supabase_project_url

NEXT_PUBLIC_SUPABASE_ANON_KEY=your_supabase_anon_key
```

Start the development server:

```
npm run dev -- --port 3001
```

Access the application at:

```
http://localhost:3001
```

## **🔌 Backend API Endpoints**

The Express backend currently exposes the following endpoints:

| Method | Endpoint                     | Description                                       |
| ------ | ---------------------------- | ------------------------------------------------- |
| GET    | `/`                          | Backend health check                              |
| GET    | `/test-auth`                 | Verify authenticated user JWT                     |
| GET    | `/api/session`               | Generate an ephemeral OpenAI Realtime session key |
| POST   | `/api/chat/stream`           | Stream AI chatbot responses                       |
| POST   | `/api/chat/end`              | Clear chatbot conversation history                |
| POST   | `/api/plant-disease/analyze` | Analyze plant images using AI                     |

### **Plant Disease Detection**

The disease detection endpoint accepts a Base64-encoded image.

**Request:**

```
POST /api/plant-disease/analyze
Content-Type: application/json
```

```
{
  "imageBase64": "data:image/jpeg;base64,..."
}
```

**Response:**

```
{
  "diagnosis": "Plant disease analysis and treatment recommendations."
}
```

### **AI Chat Streaming**

The chatbot endpoint accepts a user message and streams the generated response.

**Request:**

```
POST /api/chat/stream
Content-Type: application/json
```

```
{
  "message": "How can I protect my wheat crop from pests?"
}
```

The backend streams the AI-generated response as text chunks, allowing the frontend to display the response progressively.

## **🔐 Authentication & Security**

The application uses Supabase Authentication for user authentication.

- Supabase handles user registration and login.
- The backend verifies JWT tokens using the Supabase JWT secret.
- Protected endpoints use Express authentication middleware.
- Supabase credentials are configured through environment variables.

**Security considerations:**

- Never commit API keys, JWT secrets, or `.env` files.
- Keep privileged credentials exclusively on the backend.
- Configure appropriate Supabase Row Level Security (RLS) policies.
- Restrict CORS to trusted frontend origins.
- Implement rate limiting and request validation before production deployment.

## **📊 Future Enhancements**

Potential improvements include:

- Integration of agricultural datasets for more accurate crop recommendations.
- Advanced crop disease classification using specialized computer vision models.
- Personalized farming recommendations based on soil conditions and crop history.
- Integration with agricultural market prices.
- Automated notifications for weather changes and pest outbreaks.
- Multilingual AI assistance for regional Indian languages.
- Historical crop performance and yield analytics.

## **🤝 Contributing**

Contributions, suggestions, and bug reports are welcome.

1. Fork the repository.
2. Create a feature branch.
3. Commit your changes.
4. Push the branch.
5. Submit a pull request.

## **📄 License**

The backend package currently specifies the ISC license. A repository-wide license should be established before distributing the complete project.

**Kisaan Sahayak — Empowering farmers with AI-driven agricultural assistance. 🌾**

**A small recommendation before publishing:** Your current `weather/page.tsx` contains a Tomorrow\.io API key directly in frontend code. Rotate that key and move weather API requests to the backend before making the repository public.
