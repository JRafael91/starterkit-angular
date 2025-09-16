# Angular Kickstarter 🚀

A modern and robust starter kit for Angular 20 applications with development best practices, testing, and code quality.

## 📋 Table of Contents

- [Features](#features)
- [Included Technologies](#included-technologies)
- [Installation](#installation)
- [Available Scripts](#available-scripts)
- [Tools Configuration](#tools-configuration)
- [Project Structure](#project-structure)
- [Development Workflow](#development-workflow)
- [Contributing](#contributing)

## ✨ Features

- **Angular 20**: Latest framework version with all modern features
- **Server-Side Rendering (SSR)**: Configured and ready to use
- **Testing with Jest**: Complete configuration for unit testing
- **ESLint**: Automatic linting to maintain code quality
- **Prettier**: Automatic code formatting for consistency
- **Husky**: Git hooks to automate pre-commit tasks
- **Lint-staged**: Tool execution only on modified files
- **TypeScript**: Optimized configuration for development

## 🛠 Included Technologies

### Framework and Core
- **Angular 20.1.0** - Main framework
- **TypeScript 5.8** - Programming language
- **Express 5.1** - Server for SSR

### Testing
- **Jest 30.0** - Testing framework
- **@angular-builders/jest** - Angular + Jest integration
- **jest-preset-angular** - Angular-specific preset

### Code Quality
- **ESLint 9.29** - Code linting
- **@angular-eslint** - Angular-specific rules
- **Prettier 3.6** - Code formatting
- **TypeScript ESLint** - TypeScript static analysis

### DevOps and Automation
- **Husky 9.1** - Git hooks
- **lint-staged 16.1** - Execution on staged files
- **Angular CLI 20.1** - Development tools

## 🚀 Installation

### Prerequisites
- Node.js 18+ 
- npm, yarn or bun

### Installation Steps

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd angular-kickstarter
   ```

2. **Install dependencies**
   ```bash
   # With npm
   npm install
   
   # With yarn
   yarn install
   
   # With bun
   bun install
   ```

3. **Set up Git hooks**
   ```bash
   npm run prepare
   ```

4. **Start the application**
   ```bash
   npm start
   ```

## 📜 Available Scripts

### Development
- `npm start` - Starts the development server
- `npm run build` - Builds the application for production
- `npm run watch` - Builds in watch mode for development

### Testing
- `npm test` - Runs tests once
- `npm run test:watch` - Runs tests in watch mode
- `npm run test:watchAll` - Runs all tests in watch mode
- `npm run test:coverage` - Runs tests with coverage report

### Code Quality
- `npm run lint` - Runs ESLint
- `npm run format` - Formats code with Prettier
- `npm run format:check` - Checks formatting without modifying files
- `npm run prettier:check` - Checks Prettier formatting
- `npm run prettier:write` - Applies Prettier formatting

### SSR
- `npm run serve:ssr:angular-kickstarter` - Serves the application with SSR

## ⚙️ Tools Configuration

### Jest
Jest configuration is optimized for Angular:

```typescript
// jest.config.ts
export default {
  preset: 'jest-preset-angular',
  setupFilesAfterEnv: ['<rootDir>/setup-jest.ts'],
  moduleDirectories: ['node_modules', '<rootDir>'],
  testMatch: ['**/+(*.)+(spec).+(ts)'],
} satisfies Config;
```

### Prettier
Custom configuration for code consistency:

- **Line width**: 120 characters
- **Single quotes**: Enabled
- **Semicolons**: Always
- **Spaces**: 2 spaces for indentation
- **Special support**: For Angular templates

### ESLint
Configuration with:
- Base JavaScript/TypeScript rules
- Angular-specific rules
- Prettier integration to avoid conflicts

### Husky + Lint-staged
Pre-commit automation that executes:

1. **For TypeScript files** (`.ts`):
   - Formatting with Prettier
   - Linting with ESLint

2. **For templates** (`.html`):
   - Formatting with Prettier
   - Linting with ESLint

3. **For styles** (`.css`):
   - Formatting with Prettier

## 📁 Project Structure

```
angular-kickstarter/
├── src/
│   ├── app/                 # Main application module
│   │   ├── app.config.ts    # Application configuration
│   │   ├── app.routes.ts    # Route definitions
│   │   └── app.ts           # Root component
│   ├── main.ts              # Application entry point
│   ├── main.server.ts       # SSR entry point
│   └── styles.css           # Global styles
├── public/                  # Static files
├── .husky/                  # Git hooks configuration
├── jest.config.ts           # Jest configuration
├── .prettierrc              # Prettier configuration
├── eslint.config.mjs        # ESLint configuration
└── package.json             # Dependencies and scripts
```

## 🔄 Development Workflow

### 1. Local Development
```bash
# Start development server
npm start

# In another terminal, run tests in watch mode
npm run test:watch
```

### 2. Before Commit
The automated system will execute:
1. Automatic formatting with Prettier
2. Code analysis with ESLint
3. Test verification (if configured in pre-commit)

### 3. Useful Commands
```bash
# Check code quality
npm run lint
npm run format:check

# Run tests with coverage
npm run test:coverage

# Build for production
npm run build
```

## 🎯 Implemented Best Practices

### Code Quality
- **Automatic linting**: ESLint configured with Angular rules
- **Consistent formatting**: Prettier with custom configuration
- **Type safety**: TypeScript with strict configuration

### Testing
- **Jest**: Fast and modern testing framework
- **Coverage reports**: Automatic coverage reports
- **Angular Testing Utilities**: Complete Angular integration

### Automation
- **Pre-commit hooks**: Automatic verification before commits
- **Lint-staged**: Optimization running only on modified files
- **npm scripts**: Unified commands for all tasks

### Development
- **Hot reload**: Automatic reload in development
- **SSR ready**: Configuration ready for Server-Side Rendering
- **Modern TypeScript**: Updated configuration

## 🤝 Contributing

1. Fork the project
2. Create a branch for your feature (`git checkout -b feature/new-functionality`)
3. Commit your changes (`git commit -m 'Add new functionality'`)
4. Push to the branch (`git push origin feature/new-functionality`)
5. Open a Pull Request

## 📝 Additional Notes

- This starter kit is configured to use **Bun** as package manager, but is compatible with npm and yarn
- ESLint and Prettier configuration is optimized to avoid conflicts
- Tests are configured to run with Jest instead of Angular's default test runner
- The project includes SSR configuration, but can be used as SPA without modifications

---

**Happy coding!** 🎉