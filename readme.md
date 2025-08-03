# AI Chat Frontend

A modern, production-ready AI chat application built with React, TypeScript, and Tailwind CSS. This starter template provides a solid foundation for building AI-powered applications with a focus on developer experience and deployment readiness.

## 🚀 Features

- **Modern Tech Stack**: React 18, TypeScript, Vite, Tailwind CSS
- **AI Integration Ready**: Structured for easy integration with OpenAI, Claude, or other AI APIs
- **Beautiful UI**: Glassmorphism design with smooth animations
- **Developer Experience**: ESLint, Prettier, Vitest, hot reload
- **Production Ready**: Optimized builds, proper error handling, accessibility
- **One-Click Deploy**: Pre-configured for Vercel deployment

## 🛠️ Tech Stack

- **Framework**: React 18 with TypeScript
- **Build Tool**: Vite
- **Styling**: Tailwind CSS with custom animations
- **Icons**: Lucide React
- **Testing**: Vitest + Testing Library
- **Linting**: ESLint + Prettier
- **Deployment**: Vercel (configured)

## 🏃‍♂️ Quick Start

### Prerequisites

- Node.js 18+ 
- npm (or yarn/pnpm)

### Installation

```bash
# Clone the repository
git clone <your-repo-url>
cd ai-chat-frontend

# Install dependencies
npm install

# Start development server
npm run dev
```

The application will be available at `http://localhost:3000`

## 📝 Available Scripts

```bash
# Development
npm run dev          # Start dev server with hot reload
npm run build        # Build for production
npm run preview      # Preview production build locally

# Code Quality
npm run lint         # Run ESLint
npm run lint:fix     # Fix ESLint issues automatically
npm run format       # Format code with Prettier
npm run format:check # Check code formatting

# Testing
npm run test         # Run tests
npm run test:ui      # Run tests with UI
npm run test:coverage # Run tests with coverage report
```

## 🚀 Deployment

### Deploy to Vercel

1. **One-click deploy**: [![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=your-repo-url)

2. **Manual deployment**:
   ```bash
   # Install Vercel CLI
   npm i -g vercel
   
   # Deploy
   vercel
   ```

### Environment Variables

For production deployment, set these environment variables:

```bash
VITE_API_URL=your-backend-api-url
VITE_OPENAI_API_KEY=your-openai-key  # Optional: for client-side calls
```

## 🔧 Configuration

### AI API Integration

Replace the mock API call in `src/App.tsx`:

```typescript
// Replace mockAICall function with:
const callAI = async (prompt: string, apiKey: string) => {
  const response = await fetch('/api/chat', {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json',
      'Authorization': `Bearer ${apiKey}`
    },
    body: JSON.stringify({ 
      messages: [{ role: 'user', content: prompt }] 
    })
  });
  
  const data = await response.json();
  return data.choices[0].message.content;
};
```

### Customization

- **Colors**: Edit `tailwind.config.js` to change the color scheme
- **Fonts**: Add custom fonts in `src/index.css`
- **Components**: Create reusable components in `src/components/`
- **API**: Add API utilities in `src/lib/` or `src/utils/`

## 📁 Project Structure

```
src/
├── components/          # Reusable UI components
├── hooks/              # Custom React hooks
├── lib/                # Utilities and API clients
├── test/               # Test setup and utilities
├── types/              # TypeScript type definitions
├── App.tsx             # Main application component
├── main.tsx           # Application entry point
└── index.css          # Global styles and Tailwind imports
```

## 🧪 Testing

This project uses Vitest for testing:

```bash
# Run tests
npm run test

# Run tests in watch mode
npm run test -- --watch

# Run tests with UI
npm run test:ui

# Generate coverage report
npm run test:coverage
```

## 📦 Building for Production

```bash
# Create optimized production build
npm run build

# Preview the production build locally
npm run preview
```

The build outputs to the `dist/` directory and includes:
- Code splitting for optimal loading
- Tree shaking to eliminate unused code
- Asset optimization and compression
- Source maps for debugging

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/amazing-feature`
3. Commit your changes: `git commit -m 'Add amazing feature'`
4. Push to the branch: `git push origin feature/amazing-feature`
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- [React](https://reactjs.org/) - The web framework used
- [Vite](https://vitejs.dev/) - Fast build tool
- [Tailwind CSS](https://tailwindcss.com/) - Utility-first CSS framework
- [Lucide](https://lucide.dev/) - Beautiful icons

---

**Ready to build something amazing?** 🚀

This starter gives you everything you need to create a production-ready AI application. Fork it, customize it, and ship it!
