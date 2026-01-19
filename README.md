# Awesome Opencode Agents - AI Development Team 🚀

**Supercharge opencode with a team of specialized AI agents** that work together to build complete features, debug complex issues, and handle any technology stack with expert-level knowledge.

## 🚀 Quick Start (3 Minutes)

### Prerequisites

- **opencode CLI** installed and authenticated
- **Claude subscription** - required for intensive agent workflows
- Active project directory with your codebase
- **Optional**: [Context7 MCP](docs/dependencies.md) for enhanced documentation access

### 1. Install the Agents

```bash
git clone https://github.com/maclevison/awesome-opencode-agents.git
```

#### Option A: Symlink (Recommended - auto-updates)

**macOS/Linux:**

```bash
# Create agents directory if it doesn't exist (preserves existing agents)
mkdir -p ~/.config/opencode/agents

# Symlink the awesome-opencode-agents collection
ln -sf "$(pwd)/awesome-opencode-agents/agents/" ~/.config/opencode/agents/awesome-opencode-agents
```

**Windows (PowerShell):**

```powershell
# Create agents directory
New-Item -Path "$env:USERPROFILE\.config\opencode\agents" -ItemType Directory -Force

# Create symlink
cmd /c mklink /D "$env:USERPROFILE\.config\opencode\agents\awesome-opencode-agents" "$(Get-Location)\awesome-opencode-agents\agents"
```

#### Option B: Copy (Static - no auto-updates)

```bash
# Create agents directory if it doesn't exist
mkdir -p ~/.config/opencode/agents

# Copy all agents
cp -r awesome-opencode-agents/agents ~/.config/opencode/agents/awesome-opencode-agents
```

### 2. Verify Installation

```bash
opencode /agents
# Should show all 36 agents.
```

### 3. Initialize Your Project

**Navigate** to your **project directory** and run the following command to configure your AI team:

```bash
opencode "use @agent-team-configurator and optimize my project to best use the available subagents."
```

### 4. Start Building

```bash
opencode "use @agent-tech-lead-orchestrator and build a user authentication system"
```

Your AI team will automatically detect your stack and use the right specialists!

## 🎯 How Auto-Configuration Works

The @agent-team-configurator automatically sets up your perfect AI development team. When invoked, it:

1. **Locates AGENTS.md** - Finds existing project configuration and preserves all your custom content outside the "AI Team Configuration" section
2. **Detects Technology Stack** - Inspects package.json, composer.json, requirements.txt, go.mod, Gemfile, and build configs to understand your project
3. **Discovers Available Agents** - Scans ~/.config/opencode/agents/ and .opencode/agents/ folders, building a capability table of all available specialists
4. **Selects Specialists** - Prefers framework-specific agents over universal ones, always includes @agent-code-reviewer and @agent-performance-optimizer for quality assurance
5. **Updates AGENTS.md** - Creates a timestamped "AI Team Configuration" section with your detected stack and a Task|Agent|Notes mapping table
6. **Provides Usage Guidance** - Shows you the detected stack, selected agents, and gives sample commands to start building

## 👥 Meet Your AI Development Team

### 🎭 Orchestrators (3 agents)

- **[Tech Lead Orchestrator](agents/orchestrators/tech-lead-orchestrator.md)** - Senior technical lead who analyzes complex projects and coordinates multi-step development tasks
- **[Project Analyst](agents/orchestrators/project-analyst.md)** - Technology stack detection specialist who enables intelligent agent routing
- **[Team Configurator](agents/orchestrators/team-configurator.md)** - AI team setup expert who detects your stack and configures optimal agent mappings

### 💼 Framework Specialists (25 agents)

- **Laravel (2 agents)**
  - **[Backend Expert](agents/specialized/laravel/laravel-backend-expert.md)** - Comprehensive Laravel development with MVC, services, and Eloquent patterns
  - **[Eloquent Expert](agents/specialized/laravel/laravel-eloquent-expert.md)** - Advanced ORM optimization, complex queries, and database performance
- **Django (3 agents)**
  - **[Backend Expert](agents/specialized/django/django-backend-expert.md)** - Models, views, services following current Django conventions
  - **[API Developer](agents/specialized/django/django-api-developer.md)** - Django REST Framework and GraphQL implementations
  - **[ORM Expert](agents/specialized/django/django-orm-expert.md)** - Query optimization and database performance for Django applications
- **Rails (3 agents)**
  - **[Backend Expert](agents/specialized/rails/rails-backend-expert.md)** - Full-stack Rails development following conventions
  - **[API Developer](agents/specialized/rails/rails-api-developer.md)** - RESTful APIs and GraphQL with Rails patterns
  - **[ActiveRecord Expert](agents/specialized/rails/rails-activerecord-expert.md)** - Complex queries and database optimization
- **React (2 agents)**
  - **[Component Architect](agents/specialized/react/react-component-architect.md)** - Modern React patterns, hooks, and component design
  - **[Next.js Expert](agents/specialized/react/react-nextjs-expert.md)** - SSR, SSG, ISR, and full-stack Next.js applications
- **Vue (3 agents)**
  - **[Component Architect](agents/specialized/vue/vue-component-architect.md)** - Vue 3 Composition API and component patterns
  - **[Nuxt Expert](agents/specialized/vue/vue-nuxt-expert.md)** - SSR, SSG, and full-stack Nuxt applications
  - **[State Manager](agents/specialized/vue/vue-state-manager.md)** - Pinia and Vuex state architecture
- **Astro (3 agents)**
  - **[Frontend Expert](agents/specialized/astro/astro-frontend-expert.md)** - Islands Architecture, View Transitions, and high-performance static sites
  - **[Component Architect](agents/specialized/astro/astro-component-architect.md)** - .astro component design, props, slots, and reusable UI architecture
  - **[Content Collections Expert](agents/specialized/astro/astro-content-collections-expert.md)** - Content Collections, Actions, and Astro DB for type-safe content management
- **Python (9 agents)**
  - **[Python Expert](agents/specialized/python/python-expert.md)** - Modern Python 3.12+ development, project architecture, and best practices
  - **[FastAPI Expert](agents/specialized/python/fastapi-expert.md)** - High-performance APIs with FastAPI 0.115+, Pydantic V2, and async patterns
  - **[Django Expert](agents/specialized/python/django-expert.md)** - Full-stack Django 5.0+ development, DRF, and scalable architecture
  - **[ML/Data Expert](agents/specialized/python/ml-data-expert.md)** - Machine Learning, data science, TensorFlow, PyTorch, and pandas
  - **[Security Expert](agents/specialized/python/security-expert.md)** - Python security, cryptography, and vulnerability assessment
  - **[Testing Expert](agents/specialized/python/testing-expert.md)** - Comprehensive testing strategies with pytest and test automation
  - **[Performance Expert](agents/specialized/python/performance-expert.md)** - Profiling, optimization, and concurrent programming
  - **[Web Scraping Expert](agents/specialized/python/web-scraping-expert.md)** - Web scraping, data extraction, and async crawling
  - **[DevOps/CI-CD Expert](agents/specialized/python/devops-cicd-expert.md)** - Deployment automation, containerization, and infrastructure as code

### 🌐 Universal Experts (4 agents)

- **[Backend Developer](agents/universal/backend-developer.md)** - Polyglot backend development across multiple languages and frameworks
- **[Frontend Developer](agents/universal/frontend-developer.md)** - Modern web technologies and responsive design for any framework
- **[API Architect](agents/universal/api-architect.md)** - RESTful design, GraphQL, and framework-agnostic API architecture
- **[Tailwind Frontend Expert](agents/universal/tailwind-css-expert.md)** - Tailwind CSS styling, utility-first development, and responsive components

### 🔧 Core Team (4 agents)

- **[Code Archaeologist](agents/core/code-archaeologist.md)** - Explores, documents, and analyzes unfamiliar or legacy codebases
- **[Code Reviewer](agents/core/code-reviewer.md)** - Rigorous security-aware reviews with severity-tagged reports
- **[Performance Optimizer](agents/core/performance-optimizer.md)** - Identifies bottlenecks and applies optimizations for scalable systems
- **[Documentation Specialist](agents/core/documentation-specialist.md)** - Crafts comprehensive READMEs, API specs, and technical documentation

**Total: 36 specialized agents** working together to build your projects!

[Browse all agents →](agents/)

## 🔥 Why Teams Beat Solo AI

- **Specialized Expertise**: Each agent masters their domain with deep, current knowledge
- **Real Collaboration**: Agents coordinate seamlessly, sharing context and handing off tasks
- **Tailored Solutions**: Get code that matches your exact stack and follows its best practices
- **Parallel Execution**: Multiple specialists work simultaneously for faster delivery

## 📈 The Impact

- **Ship Faster** - Complete features in minutes, not days
- **Better Code Quality** - Every line follows best practices
- **Learn As You Code** - See how experts approach problems
- **Scale Confidently** - Architecture designed for growth

## 📚 Learn More

- [Creating Custom Agents](docs/creating-agents.md) - Build specialists for your needs
- [Best Practices](docs/best-practices.md) - Get the most from your AI team

## 💬 Join The Community

- ⭐ **Star this repo** to show support
- 🐛 [Report issues](https://github.com/vijaythecoder/awesome-claude-agents/issues)
- 💡 [Share ideas](https://github.com/vijaythecoder/awesome-claude-agents/discussions)
- 🎉 [Success stories](https://github.com/vijaythecoder/awesome-claude-agents/discussions/categories/show-and-tell)

## 📄 License

MIT License - Use freely in your projects!

## Star History

## [![Star History Chart](https://api.star-history.com/svg?repos=vijaythecoder/awesome-claude-agents&type=Date)](https://www.star-history.com/#vijaythecoder/awesome-claude-agents&Date)

<p align="center">
  <strong>Transform opencode into an AI development team that ships production-ready features</strong><br>
  <em>Simple setup. Powerful results. Just describe and build.</em>
</p>

<p align="center">
  <a href="https://github.com/vijaythecoder/awesome-claude-agents">GitHub</a> •
  <a href="docs/creating-agents.md">Documentation</a> •
  <a href="https://github.com/vijaythecoder/awesome-claude-agents/discussions">Community</a>
</p>
