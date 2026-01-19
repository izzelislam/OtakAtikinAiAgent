# OtakAtikin AI Agent

AI Content & Strategy Assistant platform yang membantu content creator dan UMKM menghasilkan konten dan strategi penjualan.

## Features

- **Brainstorm Mode**: Generate ideas, angles, hooks, dan positioning
- **Build Mode**: Guided content creation melalui 4 tahapan (brainstorming → mapping → task breakdown → execution)
- **Quick Task Mode**: Generate caption, copywriting, carousel text, dan reels script
- **4 AI Presets**: Content Creator, Copywriter, Advertiser, UMKM Assistant
- **Provider Agnostic**: Support OpenAI dan Anthropic dengan custom configuration

## Tech Stack

- **Backend**: Hono (TypeScript)
- **Frontend**: React + Tailwind CSS + Base UI
- **AI Providers**: OpenAI, Anthropic
- **Testing**: Vitest

## Project Structure

```
├── packages/
│   ├── backend/          # Hono API server
│   │   ├── src/
│   │   │   ├── handlers/     # Mode handlers (Brainstorm, Build, QuickTask)
│   │   │   ├── presets/      # AI preset configurations
│   │   │   ├── prompts/      # Prompt builder service
│   │   │   ├── providers/    # AI provider adapters
│   │   │   └── types/        # TypeScript type definitions
│   │   └── dist/         # Compiled JavaScript
│   └── frontend/         # React SPA
│       ├── src/
│       │   ├── components/   # React components
│       │   ├── services/     # API client
│       │   ├── store/        # State management
│       │   └── types/        # TypeScript types
│       └── dist/         # Built frontend assets
└── .kiro/specs/          # Feature specifications
```

## Setup & Development

### Prerequisites

- Node.js 18+
- npm 9+

### Installation

```bash
# Install dependencies
npm install

# Build both packages
npm run build
```

### Environment Variables

Create `.env` file in `packages/backend/`:

```env
# Required: Choose your AI provider
AI_PROVIDER=openai  # or 'anthropic'

# OpenAI Configuration
OPENAI_API_KEY=your_openai_api_key
OPENAI_BASE_URL=https://api.openai.com/v1  # optional, custom endpoint
OPENAI_MODEL=gpt-4o  # optional, custom model

# Anthropic Configuration  
ANTHROPIC_API_KEY=your_anthropic_api_key
ANTHROPIC_BASE_URL=https://api.anthropic.com  # optional, custom endpoint
ANTHROPIC_MODEL=claude-3-5-sonnet-20241022  # optional, custom model
```

### Running the Application

```bash
# Development mode (both frontend and backend)
npm run dev

# Or run individually:
cd packages/backend && npm run dev    # Backend on http://localhost:8000
cd packages/frontend && npm run dev   # Frontend on http://localhost:5173
```

### Testing

```bash
# Run all tests
npm run test

# Run backend tests only
cd packages/backend && npm run test

# Run tests in watch mode
cd packages/backend && npm run test:watch
```

## API Endpoints

### POST /ai/brainstorm
Generate ideas, angles, hooks, dan positioning.

```json
{
  "preset": "content_creator",
  "input": "Tips produktivitas untuk remote worker"
}
```

### POST /ai/build/init
Initialize Build Mode project.

```json
{
  "preset": "copywriter", 
  "goal": "Increase product sales",
  "targetAudience": "Young professionals",
  "contentType": "Email campaign"
}
```

### POST /ai/build/next
Progress to next stage in Build Mode.

```json
{
  "projectId": "project-uuid",
  "preset": "copywriter",
  "edits": "Optional feedback"
}
```

### POST /ai/quick
Generate quick content.

```json
{
  "preset": "advertiser",
  "taskType": "caption",
  "input": "Promosi produk skincare baru"
}
```

## Available Presets

1. **content_creator**: Friendly, engaging, algorithm-aware
2. **copywriter**: Persuasive, conversion-focused, AIDA framework
3. **advertiser**: Direct, urgent, PAS framework
4. **umkm_assistant**: Supportive, practical, simple language

## Available Task Types

- `caption`: Social media captions with hashtags
- `product_copy`: Product copywriting (headline, body, CTA)
- `service_copy`: Service copywriting (headline, body, CTA)
- `carousel_text`: Multi-slide carousel content
- `reels_script`: Video script with hook, body, CTA, duration

## Testing Coverage

- ✅ Unit tests for PromptBuilder service
- ✅ Integration tests for all API endpoints
- ✅ End-to-end flow tests for all modes
- ✅ Validation tests for all input types
- ✅ CORS configuration tests

## License

MIT License