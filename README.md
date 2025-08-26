# 🚀 Monorepo Boilerplate

A modern, full-stack monorepo boilerplate built with React, TypeScript, TailwindCSS, and Express.js. This project provides a scalable foundation for building web applications with a clean separation between client and server packages.

## ✨ Features

- **🏗️ Monorepo Architecture** - Organized workspace structure for scalable development
- **⚛️ React 19** - Latest React with modern hooks and features
- **🔷 TypeScript** - Full type safety across the entire project
- **🎨 TailwindCSS 4** - Utility-first CSS framework with latest features
- **🚀 Vite** - Lightning-fast build tool and dev server
- **🖥️ Express.js** - Fast, unopinionated web framework for Node.js
- **🐰 Bun** - Fast JavaScript runtime and package manager
- **🎭 Shadcn/ui** - Beautiful, accessible UI components
- **📝 ESLint** - Code quality and consistency
- **💅 Prettier** - Code formatting
- **🐕 Husky** - Git hooks for code quality
- **🔍 Lint-staged** - Run linters on staged files

## 📁 Project Structure

```
monorepo-boilerplate/
├── packages/
│   ├── client/                 # Frontend React application
│   │   ├── src/
│   │   │   ├── components/     # Reusable UI components
│   │   │   │   └── ui/        # Shadcn/ui components
│   │   │   ├── lib/           # Utility functions and helpers
│   │   │   ├── assets/        # Static assets
│   │   │   ├── App.tsx        # Main application component
│   │   │   ├── main.tsx       # Application entry point
│   │   │   └── index.css      # Global styles and TailwindCSS
│   │   ├── public/            # Public assets
│   │   ├── components.json    # Shadcn/ui configuration
│   │   ├── vite.config.ts     # Vite configuration
│   │   └── package.json       # Client dependencies
│   │
│   └── server/                # Backend Express.js application
│       ├── index.ts           # Server entry point
│       └── package.json       # Server dependencies
│
├── package.json               # Root workspace configuration
├── bun.lock                   # Bun lock file
└── tsconfig.json             # Root TypeScript configuration
```

## 🛠️ Technologies

### Frontend (Client)
- **React 19** - Modern React with concurrent features
- **TypeScript 5.8** - Type-safe JavaScript
- **TailwindCSS 4** - Utility-first CSS framework
- **Vite 7** - Fast build tool and dev server
- **Shadcn/ui** - Beautiful, accessible UI components
- **Lucide React** - Beautiful & consistent icon toolkit
- **Class Variance Authority** - Component variant management

### Backend (Server)
- **Express.js 5** - Fast, unopinionated web framework
- **TypeScript 5** - Type-safe Node.js development
- **Bun** - Fast JavaScript runtime

### Development Tools
- **Bun** - Package manager and runtime
- **ESLint** - Code linting
- **Prettier** - Code formatting
- **Husky** - Git hooks
- **Lint-staged** - Staged file linting

## 🚀 Getting Started

### Prerequisites

- **Bun** - Install from [bun.sh](https://bun.sh)
- **Node.js 18+** (if not using Bun)

### Installation

1. **Clone the repository**
   ```bash
   git clone Monorepo-boilerplate.git
   cd monorepo-boilerplate
   ```

2. **Install dependencies**
   ```bash
   bun install
   ```

3. **Set up environment variables**
   ```bash
   # Create .env file in packages/server/
   cd packages/server
   cp .env.example .env  # if available
   # or create .env manually
   ```

### Development

#### Start both client and server
```bash
# From root directory
bun run dev
```

#### Start only the client
```bash
cd packages/client
bun run dev
```

#### Start only the server
```bash
cd packages/server
bun run dev
```

### Building

#### Build client for production
```bash
cd packages/client
bun run build
```

#### Build server for production
```bash
cd packages/server
bun run build
```

## 📱 Available Scripts

### Root Directory
- `bun run dev` - Start development server
- `bun run format` - Format code with Prettier
- `bun run prepare` - Setup Husky git hooks

### Client Package
- `bun run dev` - Start Vite dev server
- `bun run build` - Build for production
- `bun run lint` - Run ESLint
- `bun run preview` - Preview production build

### Server Package
- `bun run start` - Start production server
- `bun run dev` - Start development server with watch mode

## 🌐 Development URLs

- **Client**: http://localhost:5173
- **Server**: http://localhost:3000
- **API Proxy**: `/api/*` → `http://localhost:3000/api/*`

## 🎨 UI Components

This project includes Shadcn/ui components configured with:
- **Style**: New York design system
- **Base Color**: Neutral
- **CSS Variables**: Enabled
- **Icon Library**: Lucide React

### Adding New Components
```bash
cd packages/client
bunx shadcn@latest add <component-name>
```

## 🔧 Configuration Files

- **`components.json`** - Shadcn/ui configuration
- **`vite.config.ts`** - Vite build configuration
- **`tsconfig.json`** - TypeScript configuration
- **`eslint.config.js`** - ESLint rules
- **`tailwind.config.js`** - TailwindCSS configuration

## 📦 Package Management

This monorepo uses Bun workspaces for package management:
- **Root dependencies** - Shared development tools
- **Client dependencies** - Frontend-specific packages
- **Server dependencies** - Backend-specific packages

## 🚀 Deployment

### Client Deployment
The client builds to a static bundle that can be deployed to:
- Vercel
- Netlify
- AWS S3
- Any static hosting service

### Server Deployment
The server can be deployed to:
- Railway
- Render
- Heroku
- AWS EC2
- Any Node.js hosting service

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Run linting and formatting
5. Submit a pull request

## 📝 License

This project is licensed under the MIT License.

## 🙏 Acknowledgments

- [Shadcn/ui](https://ui.shadcn.com/) for beautiful UI components
- [Vite](https://vitejs.dev/) for fast development experience
- [TailwindCSS](https://tailwindcss.com/) for utility-first CSS
- [Bun](https://bun.sh/) for fast JavaScript runtime

---

**Happy coding! 🎉**
