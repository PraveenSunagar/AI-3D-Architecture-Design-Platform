🏗️ ArchAI Studio – AI-Powered 3D Architecture & Interior Design Platform

<p align="center">
  <b>Design Smarter. Visualize Better. Build with AI.</b>
</p>
<p align="center">
  An interactive 3D architecture and interior design platform powered by Artificial Intelligence and modern web technologies.
</p>

⸻

📌 About The Project

ArchAI Studio is an AI-powered 3D architecture and interior design web application that allows users to create, customize, and visualize building designs in an interactive 3D environment.

Users can design houses, hospitals, colleges, hotels, offices, and other buildings using AI-generated layouts and an interactive drag-and-drop 3D editor.

The platform aims to make architecture and interior design easier, smarter, and more accessible.

🎯 Project Objectives

* Develop an AI-powered architecture design platform.
* Generate building layouts using text prompts.
* Provide an interactive 3D design environment.
* Allow users to customize furniture and building materials.
* Support real-time 3D visualization.
* Provide approximate construction cost estimation.
* Export designs in multiple formats.

✨ Key Features

🤖 AI Design Generator

* Generate building layouts using text prompts.
* AI-based room arrangement.
* Automatic furniture placement.
* Support for different building categories.
* Local layout generation fallback.

🏠 Interactive 3D Design Editor

* Real-time 3D visualization.
* Drag-and-drop furniture placement.
* Move, rotate, scale, duplicate, and delete objects.
* Add walls, doors, windows, and floors.
* Object selection and multi-selection.
* Interactive camera controls.

🎨 Material Customization

* Wood
* Marble
* Tiles
* Concrete
* Glass
* Metal
* Paint
* Fabric

🏢 Building Categories

* Residential Houses
* Apartments
* Hospitals
* Colleges
* Schools
* Hotels
* Offices
* Restaurants
* Shopping Malls

💾 Project Management

* Create new projects.
* Save and auto-save designs.
* Rename projects.
* Duplicate projects.
* Delete projects.
* Reopen saved projects.

📤 Export Options

* GLB 3D Model
* GLTF 3D Model
* PNG 3D Screenshot
* PNG 2D Floor Plan
* PDF Project Report

💰 Construction Cost Estimation

* Estimate construction costs.
* Calculate based on floor area.
* Customize cost per square foot.
* Select construction finish quality.

Note: Cost estimates are approximate and are not professional construction quotations.

🛠️ Technology Stack

Technology	Purpose
React.js	Frontend
TypeScript	Programming Language
Vite	Development and Build Tool
Tailwind CSS	UI Styling
Three.js	3D Graphics
React Three Fiber	React-based 3D Rendering
React Three Drei	3D Utilities
Zustand	State Management
Node.js	Backend Runtime
Express.js	REST API
MongoDB	Database
Mongoose	Database Modeling
Gemini API	AI Integration
Scikit-learn	Not currently required by the implemented architecture

📂 Project Structure

ArchAI-Studio/
│
├── client/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── editor/
│   │   ├── dashboard/
│   │   ├── assets/
│   │   └── App.tsx
│   └── package.json
│
├── server/
│   ├── src/
│   │   ├── auth.ts
│   │   ├── projects.ts
│   │   ├── ai.ts
│   │   ├── db.ts
│   │   ├── storage.ts
│   │   └── index.ts
│   ├── data/
│   └── package.json
│
├── package.json
└── README.md

The structure above represents the main project organization; individual components and files may vary.

⚙️ Installation & Setup

1. Clone the Repository

git clone https://github.com/PraveenSunagar/ArchAI-Studio.git

2. Navigate to Project Folder

cd ArchAI-Studio

3. Install Backend Dependencies

npm --prefix server install

4. Install Frontend Dependencies

npm --prefix client install

5. Configure Environment Variables

Create a .env file inside the server directory.

PORT=5000
JWT_SECRET=your_secure_secret
MONGODB_URI=
GEMINI_API_KEY=
CLIENT_URL=http://localhost:5173

Add your MongoDB connection string and Gemini API key if you want to enable those integrations.

Important: Never upload your real API keys, passwords, or secrets to GitHub.

6. Start Backend Server

npm run dev:server

7. Start Frontend Server

Open another terminal:

npm run dev:client

8. Open Application

http://localhost:5173

🧠 AI Integration

ArchAI Studio uses Google’s Gemini API for AI-powered building layout generation.

Example prompt:

Create a modern 2BHK house with:
- Living Room
- Kitchen
- Two Bedrooms
- Two Bathrooms
- Dining Area
- Modern Furniture

The AI generates a structured layout that can be visualized and customized in the 3D editor.

When the Gemini API is not configured, the application can use its local layout generator fallback.

📸 Application Screenshots

Add your actual application screenshots here:

Dashboard	3D Design Editor
Add dashboard screenshot	Add editor screenshot
AI Design Generator	Project Management
Add AI generator screenshot	Add projects screenshot

🚀 Future Enhancements

* Advanced AI-powered interior design recommendations.
* More realistic 3D furniture models.
* Advanced architectural floor planning.
* Multi-user collaboration.
* Cloud project storage.
* Improved construction cost estimation.
* AR-based room visualization.
* More building templates.
* Advanced lighting and rendering.

🔐 Security

* JWT-based authentication.
* Server-side API key management.
* Backend request validation.
* Secure environment configuration.

👨‍💻 Developer

Praveen Sunagar

GitHub: @PraveenSunagar

📜 License

This project is developed for educational and project development purposes.

A license can be added to define permissions for reuse and distribution.

⸻

<p align="center">
  ⭐ If you find this project interesting, consider giving it a star!
</p>
<p align="center">
  **ArchAI Studio – Transforming Ideas into 3D Designs with AI.**
</p>
