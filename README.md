# 🚀 Asisten Wira AI - Fullstack Next.js

**Platform AI No-Code untuk Pemberdayaan UMKM Indonesia**

[![Next.js](https://img.shields.io/badge/Next.js-15-black?style=for-the-badge&logo=next.js)](https://nextjs.org/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5-blue?style=for-the-badge&logo=typescript)](https://www.typescriptlang.org/)
[![Supabase](https://img.shields.io/badge/Supabase-8-green?style=for-the-badge&logo=supabase)](https://supabase.com/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white)](https://tailwindcss.com/)

## 🌟 Fitur Unggulan

- 🤖 **AI Chatbot No-Code** - Buat chatbot tanpa programming
- 🧠 **Multi-Provider AI** - HuggingFace, Replicate, IBM Watson
- 📚 **Knowledge Base Management** - Kelola pengetahuan chatbot
- 🎯 **Chat Mode Selection** - KB Only, AI Only, Hybrid
- 📊 **Dashboard Analytics** - Monitor performa chatbot
- 🛡️ **JWT Authentication** - Secure API endpoints
- 🌐 **Responsive Design** - Works on all devices
- 📱 **Copy URL Feedback** - Visual confirmation saat copy
- 🔄 **Smart Response Logic** - Knowledge base priority + AI fallback

## 🚀 Quick Start

### Prerequisites

- **Node.js** 18+
- **npm** atau **yarn**
- **Supabase** account untuk database
- **AI API Keys** (HuggingFace, Replicate, IBM Watson)

### 1. Clone Repository

```bash
git clone https://github.com/mrhdayat/asisten-wira-ai-nextjs.git
cd asisten-wira-ai-nextjs/frontend
```

### 2. Install Dependencies

```bash
npm install
```

### 3. Setup Environment Variables

```bash
# Copy environment template
cp env_template.txt .env.local

# Edit .env.local dengan API keys Anda
nano .env.local
```

**Environment Variables yang Diperlukan:**

```env
# Supabase
NEXT_PUBLIC_SUPABASE_URL=your_supabase_url
NEXT_PUBLIC_SUPABASE_ANON_KEY=your_supabase_anon_key
SUPABASE_SERVICE_ROLE_KEY=your_service_role_key

# AI Services
HUGGINGFACE_API_TOKEN=your_huggingface_token
REPLICATE_API_TOKEN=your_replicate_token
IBM_ORCHESTRATE_API_KEY=your_ibm_key
IBM_ORCHESTRATE_BASE_URL=your_ibm_url

# JWT
JWT_SECRET_KEY=your_jwt_secret
JWT_ALGORITHM=HS256
ACCESS_TOKEN_EXPIRE_MINUTES=60

# App
NODE_ENV=development
NEXT_PUBLIC_APP_URL=http://localhost:3000
```

### 4. Setup Database

1. **Buka Supabase Dashboard**
2. **Jalankan SQL Schema** dari `supabase-schema.sql`
3. **Enable Row Level Security** (sudah include dalam schema)

### 5. Run Development Server

```bash
npm run dev
```

**Akses Aplikasi:**

- 🌐 **Frontend**: http://localhost:3000
- 💬 **Chat Demo**: http://localhost:3000/chat/2
- 📊 **Dashboard**: http://localhost:3000/dashboard

## 🏗️ Architecture

```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   Frontend      │    │   Backend       │    │   AI Services   │
│   (Next.js 15)  │◄──►│   (API Routes)  │◄──►│   (HuggingFace  │
│   TypeScript    │    │   JWT Auth      │    │   Replicate     │
│   Tailwind CSS  │    │   Supabase      │    │   IBM Watson)   │
└─────────────────┘    └─────────────────┘    └─────────────────┘
         │                       │                       │
         │                       │                       │
         ▼                       ▼                       ▼
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   Components    │    │   Database      │    │   Knowledge     │
│   (ShadCN UI)   │    │   (PostgreSQL)  │    │   Base          │
└─────────────────┘    └─────────────────┘    └─────────────────┘
```

## 🛠️ Tech Stack

### Frontend

- **Next.js 15** - React framework dengan App Router
- **TypeScript** - Type safety dan development experience
- **Tailwind CSS** - Utility-first CSS framework
- **ShadCN UI** - Beautiful dan accessible components
- **Framer Motion** - Smooth animations (opsional)

### Backend

- **Next.js API Routes** - Backend logic dalam Next.js
- **JWT Authentication** - Secure API endpoints
- **Supabase Client** - Database operations
- **Middleware** - Route protection

### AI & ML

- **HuggingFace** - OpenAI GPT-OSS-20B via Router API
- **Replicate** - IBM Granite 3.3-8B Instruct
- **IBM Watson Orchestrate** - Enterprise AI models
- **Multi-tier Fallback** - Robust AI service dengan priority

### Database & Infrastructure

- **Supabase** - Backend-as-a-Service
- **PostgreSQL** - Relational database
- **Row Level Security** - Data protection
- **Real-time Subscriptions** - Live updates

## 📚 Features Detail

### 🤖 AI Chatbot System

**Chat Mode Selection:**

- **📚 Knowledge Base Only** - Hanya jawab dari data manual
- **🤖 AI Mode** - Gunakan AI untuk semua pertanyaan
- **🔄 Hybrid Mode** - KB priority + AI fallback

**AI Service Priority:**

1. **HuggingFace** - OpenAI GPT-OSS-20B (Primary)
2. **Replicate** - IBM Granite 3.3-8B (Secondary)
3. **IBM Watson** - Orchestrate (Demo/Enterprise)

### 📊 Dashboard Management

**Chatbot Management:**

- ✅ **Create** - Buat chatbot baru
- 📝 **Edit** - Update informasi chatbot
- 🗑️ **Delete** - Hapus chatbot dan data terkait
- 🚀 **Deploy** - Generate deployment URL
- 📋 **Copy URL** - Dengan feedback visual

**Analytics:**

- **Total Chatbots** - Jumlah chatbot aktif
- **Total Percakapan** - Total conversations
- **Rata-rata Sentimen** - Average sentiment score
- **Status Aktif** - Active chatbot count

### 📚 Knowledge Base System

**Features:**

- **CRUD Operations** - Create, Read, Update, Delete
- **Category Management** - Organize by topics
- **Keyword Matching** - Smart content discovery
- **Active/Inactive** - Content lifecycle management

**Integration:**

- **Chatbot Linking** - Associate dengan chatbot
- **Auto-response** - Instant answers dari KB
- **Source Tracking** - Monitor KB vs AI usage

### 🔐 Security Features

**Authentication:**

- **JWT Tokens** - Secure API access
- **Route Protection** - Middleware security
- **Environment Variables** - Secure configuration

**Database Security:**

- **Row Level Security** - Data isolation
- **Service Role Keys** - Admin operations
- **Anonymous Keys** - Public access

## 🚀 Deployment

### Free Tier Options

**Frontend:**

- **Vercel** - Next.js native deployment
- **Netlify** - Static site hosting
- **Railway** - Fullstack deployment

**Backend:**

- **Vercel Functions** - Serverless API
- **Railway** - Container deployment
- **Render** - Free tier hosting

**Database:**

- **Supabase** - Free tier (500MB, 50K rows)

### Production Deployment

**Vercel (Recommended):**

```bash
# Install Vercel CLI
npm i -g vercel

# Deploy
vercel --prod
```

**Environment Variables:**

- Set semua environment variables di Vercel dashboard
- Pastikan `NODE_ENV=production`
- Update `NEXT_PUBLIC_APP_URL` dengan domain production

## 🧪 Testing

### Test AI Services

```bash
# Test environment variables
curl http://localhost:3000/api/test-env

# Test chat API
curl -X POST http://localhost:3000/api/chat \
  -H "Content-Type: application/json" \
  -d '{"message":"Halo","chatbot_id":"1","chat_mode":"hybrid"}'
```

### Test Knowledge Base

1. **Buat knowledge base item** via dashboard
2. **Test chat mode** Knowledge Base Only
3. **Verify response** dari KB bukan AI

## 🔧 Development

### Project Structure

```
frontend/
├── src/
│   ├── app/                    # Next.js App Router
│   │   ├── api/               # API Routes
│   │   ├── chat/              # Chat interface
│   │   ├── dashboard/         # Admin dashboard
│   │   └── globals.css        # Global styles
│   ├── components/            # Reusable components
│   │   └── ui/               # ShadCN UI components
│   └── lib/                  # Utility functions
│       ├── ai-services.ts     # AI service integration
│       ├── supabase.ts        # Database client
│       └── utils.ts           # Common utilities
├── public/                    # Static assets
└── package.json               # Dependencies
```

### Key Files

- **`src/app/api/chat/route.ts`** - Chat processing logic
- **`src/app/api/chatbots/route.ts`** - Chatbot management
- **`src/app/api/knowledge-base/route.ts`** - KB operations
- **`src/lib/ai-services.ts`** - AI service integration
- **`src/middleware.ts`** - JWT authentication

### Development Commands

```bash
# Development
npm run dev

# Build
npm run build

# Start production
npm start

# Lint
npm run lint

# Type check
npm run type-check
```

## 🐛 Troubleshooting

### Common Issues

**1. Environment Variables Not Loading:**

- Pastikan file `.env.local` ada di root frontend
- Restart development server
- Check `NEXT_PUBLIC_` prefix untuk client-side

**2. Supabase Connection Error:**

- Verify API keys di Supabase dashboard
- Check RLS policies
- Ensure database schema sudah dijalankan

**3. AI Service Errors:**

- Verify API tokens
- Check rate limits
- Monitor console logs untuk error details

**4. Build Errors:**

- Clear `.next` folder: `rm -rf .next`
- Reinstall dependencies: `rm -rf node_modules && npm install`
- Check TypeScript errors: `npm run type-check`

## 🤝 Contributing

Kami menyambut kontribusi dari komunitas!

### How to Contribute

1. **Fork** repository
2. **Create** feature branch (`git checkout -b feature/AmazingFeature`)
3. **Commit** changes (`git commit -m 'Add AmazingFeature'`)
4. **Push** ke branch (`git push origin feature/AmazingFeature`)
5. **Create** Pull Request

### Development Guidelines

- **TypeScript** - Gunakan types yang proper
- **ESLint** - Follow coding standards
- **Testing** - Test fitur baru sebelum PR
- **Documentation** - Update docs untuk fitur baru

## 📞 Support

**Community:**

- 💬 **GitHub Issues** - Bug reports dan feature requests
- 📖 **Documentation** - Comprehensive guides
- 🐛 **Troubleshooting** - Common solutions

**Development:**

- 🔧 **Setup Guide** - Step-by-step installation
- 🚀 **Deployment** - Production deployment
- 🧪 **Testing** - Testing strategies

## 🌟 Acknowledgments

- **Next.js Team** - Amazing React framework
- **Supabase** - Backend-as-a-Service platform
- **HuggingFace** - Open source AI models
- **Replicate** - Cloud AI inference
- **IBM** - Watson Orchestrate platform
- **ShadCN** - Beautiful UI components
- **Tailwind CSS** - Utility-first CSS framework

## 📈 Roadmap

**Phase 1 (Current):**

- ✅ Fullstack Next.js migration
- ✅ AI services integration
- ✅ Knowledge base management
- ✅ Dashboard analytics

**Phase 2 (Planned):**

- 🔄 Multi-language support
- 🔄 Advanced analytics
- 🔄 User management system
- 🔄 API rate limiting

**Phase 3 (Future):**

- 🚀 Mobile app
- 🚀 Advanced AI models
- 🚀 Enterprise features
- 🚀 White-label solution

---

**Made with ❤️ for UMKM Indonesia**

🌐 **Website**: Coming Soon  
📚 **Documentation**: [GitHub Wiki](https://github.com/mrhdayat/asisten-wira-ai-nextjs/wiki)  
🚀 **Demo**: [Live Demo](https://asisten-wira-ai-nextjs.vercel.app)  
💬 **Community**: [GitHub Discussions](https://github.com/mrhdayat/asisten-wira-ai-nextjs/discussions)
