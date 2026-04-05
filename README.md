# Climate Impact Dashboard

A professional climate analytics dashboard built with Next.js, Tailwind CSS, ShadCN UI, and Google Genkit AI.

## Table of Contents

- [Overview](#overview)
- [Demo](#demo)
- [Features](#features)
- [Project Structure](#project-structure)
- [Installation](#installation)
- [Environment Variables](#environment-variables)
- [Running the App](#running-the-app)
- [Production Build](#production-build)
- [Repository](#repository)
- [License](#license)

## Overview

This dashboard provides climate insights, interactive metrics, and AI-generated summaries in a modern web interface. It is designed for easy local development and GitHub publishing.

## Demo

![Climate Impact Dashboard screenshot](./screenshot.png)

> Add or replace `screenshot.png` in the repository root if you want to update the preview image.

## Features

- AI-powered climate summaries and insight generation
- Interactive dashboard charts and visualizations
- Responsive layout built with Tailwind CSS and ShadCN UI
- Google Genkit integration for natural language analysis
- Clear, modern UI for climate metrics and trends

## Project Structure

- `src/app` - Next.js App Router pages and layouts
- `src/components` - Reusable UI and dashboard components
- `src/ai` - Genkit AI flows and configuration
- `src/lib` - Utility functions and climate data logic

## Installation

### Prerequisites

- Node.js 18.x or later
- npm (included with Node.js)

### Install dependencies

```bash
npm install
```

## Environment Variables

Create a `.env.local` file in the project root with the following content:

```env
GOOGLE_GENAI_API_KEY=your_api_key_here
```

## Running the App

Start the development server:

```bash
npm run dev
```

Open the app at:

```text
http://localhost:9002
```

## Production Build

Build the app for production:

```bash
npm run build
```

Start the production server:

```bash
npm start
```

## Repository

If the repository is not yet connected to GitHub, run:

```bash
git init
git branch -M main
git remote add origin https://github.com/Abhishek-Rai04/Climate-Impact-Dashboard.git
git add .
git commit -m "Initial commit: Climate Impact Dashboard"
git push -u origin main
```

## License

This project is released under the MIT License.
