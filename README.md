# Document PDF Chat

A modern chatbot interface built with Next.js that integrates with a document PDF chat webhook.

## Features

- 🎨 Beautiful, modern UI with Tailwind CSS
- 🌓 Dark mode support
- 💬 Real-time chat interface
- 📱 Fully responsive design
- ⚡ Built with Next.js 14 and TypeScript

## Getting Started

### Installation

```bash
npm install
```

### Development

Run the development server:

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

### Build

```bash
npm run build
npm start
```

## API Integration

The application sends messages to the webhook endpoint:

```
POST https://n8n.pss.so/webhook/document-pdf-chat
Content-Type: application/json
Body: {"message": "your message here"}
```

## Tech Stack

- **Framework**: Next.js 14
- **Language**: TypeScript
- **Styling**: Tailwind CSS
- **HTTP Client**: Axios

## Project Structure

```
document-chat/
├── app/
│   ├── layout.tsx       # Root layout
│   ├── page.tsx         # Main chat page
│   └── globals.css      # Global styles
├── package.json
├── tsconfig.json
├── tailwind.config.ts
└── next.config.mjs
```

