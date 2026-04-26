# 🎯 GenAI Job Checker

> An AI-powered interview preparation platform that analyzes your resume against any job description and generates a personalized interview report — complete with mock questions, skill-gap analysis, a day-wise prep plan, and an ATS-friendly tailored resume PDF.

Built with **React 19**, **Express 5**, **MongoDB**, and **Google Gemini** via the `@google/genai` SDK.

---

## ✨ Features

- 🔐 **JWT Authentication** — Secure register / login / logout with httpOnly cookies and a token blacklist for revocation.
- 📄 **Resume Parsing** — Upload your resume as a PDF; the server extracts text using `pdf-parse`.
- 🤖 **AI-Generated Interview Report** powered by Google Gemini, including:
  - **Match Score** (0–100) between your profile and the target role
  - **Technical Questions** with the interviewer's intention and a model answer
  - **Behavioral Questions** with intention and answer guidance
  - **Skill Gaps** classified by severity (low / medium / high)
  - **Day-wise Preparation Plan** with focus area and concrete tasks
- 📚 **Report History** — Every report is persisted per user and listed on the home dashboard.
- 📑 **AI-Tailored Resume PDF** — Generates an ATS-friendly resume customized for the target job description and renders it to PDF using **Puppeteer**.
- ✅ **Structured AI Output** — Uses **Zod** schemas converted to JSON Schema (`zod-to-json-schema`) to enforce strict response shapes from Gemini.

---

## 🏗️ Tech Stack

### Frontend
| Tech | Purpose |
|------|---------|
| React 19 | UI library |
| Vite 7 | Dev server & build tool |
| React Router 7 | Client-side routing |
| Axios | HTTP client (with credentials for cookie auth) |
| Sass (SCSS) | Styling |
| ESLint 9 | Linting |

### Backend
| Tech | Purpose |
|------|---------|
| Node.js + Express 5 | HTTP server |
| MongoDB + Mongoose 9 | Database & ODM |
| `@google/genai` | Google Gemini SDK |
| Zod + `zod-to-json-schema` | AI response schema validation |
| `pdf-parse` | Extract text from uploaded resume PDFs |
| Puppeteer | Render HTML → PDF for the tailored resume |
| Multer | `multipart/form-data` file uploads |
| JSON Web Token | Stateless auth |
| bcryptjs | Password hashing |
| cookie-parser, cors | Middleware |

---

## 📁 Project Structure

```
GenerativeAi-job-checker/
├── Backend/
│   ├── server.js                       # Entry point (port 3000)
│   └── src/
│       ├── app.js                      # Express app & middleware
│       ├── config/database.js          # MongoDB connection
│       ├── controllers/
│       │   ├── auth.controller.js
│       │   └── interview.controller.js
│       ├── middlewares/
│       │   ├── auth.middleware.js      # JWT verification + blacklist check
│       │   └── file.middleware.js      # Multer upload config
│       ├── models/
│       │   ├── user.model.js
│       │   ├── blacklist.model.js
│       │   └── interviewReport.model.js
│       ├── routes/
│       │   ├── auth.routes.js
│       │   └── interview.routes.js
│       └── services/
│           └── ai.service.js           # Gemini calls + PDF generation
│
└── Frontend/
    ├── index.html
    ├── vite.config.js
    └── src/
        ├── main.jsx
        ├── App.jsx
        ├── app.routes.jsx              # Route definitions
        ├── style.scss
        └── features/
            ├── auth/
            │   ├── auth.context.jsx
            │   ├── hooks/useAuth.js
            │   ├── services/auth.api.js
            │   ├── components/Protected.jsx
            │   └── pages/{Login,Register}.jsx
            └── interview/
                ├── interview.context.jsx
                ├── hooks/useInterview.js
                ├── services/interview.api.js
                └── pages/{Home,Interview}.jsx
```

---

## 🔌 API Reference

Base URL: `http://localhost:3000`

### Auth — `/api/auth`
| Method | Endpoint | Access | Description |
|--------|----------|--------|-------------|
| POST | `/register` | Public | Register a new user (`username`, `email`, `password`) |
| POST | `/login` | Public | Log in with `email` + `password`; sets `token` cookie |
| GET | `/logout` | Public | Clears cookie and blacklists the token |
| GET | `/get-me` | Private | Returns the currently authenticated user |

### Interview — `/api/interview`
| Method | Endpoint | Access | Description |
|--------|----------|--------|-------------|
| POST | `/` | Private | Generate a new interview report. `multipart/form-data` with `resume` (PDF), `selfDescription`, `jobDescription` |
| GET | `/` | Private | List all reports for the logged-in user |
| GET | `/report/:interviewId` | Private | Fetch a single report by ID |
| POST | `/resume/pdf/:interviewReportId` | Private | Generate and download an AI-tailored resume PDF |

All private endpoints require the `token` httpOnly cookie set during login/register.

---

## 🚀 Getting Started

### Prerequisites
- **Node.js** ≥ 18
- **MongoDB** instance (local or MongoDB Atlas)
- A **Google Generative AI API key** ([Get one here](https://aistudio.google.com/app/apikey))

### 1. Clone the repository
```bash
git clone https://github.com/<your-username>/GenerativeAi-job-checker.git
cd GenerativeAi-job-checker
```

### 2. Backend setup
```bash
cd Backend
npm install
```

Create a `.env` file in `Backend/` with:
```env
MONGO_URI=mongodb://127.0.0.1:27017/genai-job-checker
JWT_SECRET=your-very-strong-secret
GOOGLE_GENAI_API_KEY=your-google-genai-api-key
```

Start the backend:
```bash
npm run dev
```
The API will be available at **http://localhost:3000**.

### 3. Frontend setup
In a new terminal:
```bash
cd Frontend
npm install
npm run dev
```
The app will be available at **http://localhost:5173**.

> The backend's CORS configuration already whitelists `http://localhost:5173` with credentials enabled.

---

## 🧠 How It Works

```
┌──────────┐   1. Upload resume + JD     ┌────────────┐
│ Frontend │ ───────────────────────────▶│  Express   │
│ (React)  │                             │  Backend   │
└──────────┘                             └─────┬──────┘
      ▲                                        │
      │ 5. Structured                          │ 2. pdf-parse
      │    JSON report                         │    extracts text
      │                                        ▼
      │                                  ┌────────────┐
      │                                  │  Gemini    │
      │                                  │  (Zod →    │
      │                                  │  JSON      │
      │                                  │  Schema)   │
      │                                  └─────┬──────┘
      │                                        │ 3. Validated JSON
      │                                        ▼
      │                                  ┌────────────┐
      └──────────────────────────────────│  MongoDB   │
                  4. Persist report      │ (Mongoose) │
                                         └────────────┘
```

For the **tailored resume PDF**, Gemini returns an HTML document conforming to a Zod schema; Puppeteer then renders it to A4 PDF and streams it back to the client.

---

## 🗄️ Data Model

**User** — `username`, `email`, `password` (bcrypt-hashed)

**InterviewReport** — `user`, `title`, `jobDescription`, `resume`, `selfDescription`, `matchScore`, `technicalQuestions[]`, `behavioralQuestions[]`, `skillGaps[]`, `preparationPlan[]`, `timestamps`

**TokenBlacklist** — invalidated JWTs (logout / revocation)

---

## 🔒 Security Notes

- Passwords are hashed with **bcryptjs** (10 rounds).
- JWTs are stored in cookies and verified per request; logged-out tokens are added to a blacklist collection.
- For production, harden the `res.cookie("token", ...)` calls with `httpOnly: true`, `secure: true`, and `sameSite: "strict"`.

---

## 🛣️ Roadmap

- [ ] Stream AI responses to the UI for faster perceived performance
- [ ] Support DOCX resumes in addition to PDF
- [ ] Save and share public report links
- [ ] Add unit & integration tests (Vitest / Jest + Supertest)
- [ ] Dockerize the stack with a single `docker-compose up`
- [ ] Deploy guides for Vercel (frontend) + Render/Railway (backend)

---

## 🤝 Contributing

Contributions are welcome! Please open an issue to discuss substantial changes before submitting a PR.

1. Fork the repo
2. Create a feature branch (`git checkout -b feat/amazing-feature`)
3. Commit your changes (`git commit -m 'feat: add amazing feature'`)
4. Push the branch (`git push origin feat/amazing-feature`)
5. Open a Pull Request

---

## 📄 License

Released under the **ISC License**. See the `LICENSE` file for details.

---

## 🙌 Acknowledgements

- [Google Generative AI SDK](https://www.npmjs.com/package/@google/genai)
- [Puppeteer](https://pptr.dev/)
- [Mongoose](https://mongoosejs.com/)
- [React](https://react.dev/) & [Vite](https://vitejs.dev/)
