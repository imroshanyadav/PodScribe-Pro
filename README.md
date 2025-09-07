# PodScribe Pro

Transform any article into a professional podcast instantly using AI-powered voice synthesis.

## Features

- **Article Scraping**: Automatically extracts content from any article URL
- **AI Script Generation**: Uses Google Gemini AI to create engaging podcast scripts
- **Voice Synthesis**: ElevenLabs AI generates natural-sounding audio
- **Instant Download**: Get your podcast as an MP3 file
- **Modern UI**: Beautiful, responsive design with 3D animations and dark theme
- **Smooth Scrolling**: Enhanced user experience with parallax effects and scroll animations

## Setup

1. Clone the repository
2. Install dependencies: `npm install`
3. Copy `.env.example` to `.env.local` and add your API keys:
   - `GEMINI_API_KEY`: Your Google Gemini API key
   - `ELEVENLABS_API_KEY`: Your ElevenLabs API key
   - `JINA_API_KEY`: (Optional) Jina AI API key for better article scraping
4. Run the development server: `npm run dev`

## API Keys Required

- **Google Gemini**: For generating podcast scripts from articles
- **ElevenLabs**: For converting text to natural-sounding speech
- **Jina AI** (Optional): For improved article content extraction

## How It Works

1. User pastes an article URL
2. System scrapes and cleans the article content using Jina AI
3. Google Gemini AI generates an engaging podcast script
4. ElevenLabs converts the script to high-quality audio
5. User can listen to and download the generated podcast

## Tech Stack

- Next.js 14 with App Router
- TypeScript
- Tailwind CSS v4
- shadcn/ui components
- React Three Fiber (3D animations)
- Google Gemini API
- ElevenLabs API
- Jina AI Reader API

## Features

- **3D Animations**: Floating geometric shapes with smooth animations
- **Dark Theme**: Beautiful dark mode with theme toggle
- **Smooth Scrolling**: Parallax effects and scroll-triggered animations
- **Error Handling**: Comprehensive error boundaries and user feedback
- **Responsive Design**: Mobile-first approach with seamless desktop experience
- **SEO Optimized**: Complete meta tags and Open Graph support
