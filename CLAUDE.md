# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a LinkedIn Learning course repository for "Claude Code 4: Agentic Coding for Professional Developers". The main application is a React-based demo called "Stargazers" - a simple character gallery application showcasing an intergalactic alliance.

## Repository Structure

The actual project code is located in the `.claude/` directory, not the repository root. The repository uses branches to correspond to different stages of the course (named as `CHAPTER#_MOVIE#`).

**Key directories:**
- `.claude/src/` - React application source code
  - `App.jsx` - Main application component
  - `components/` - React components (Nav, ListCast, Modals, ToggleTheme, etc.)
  - `main.jsx` - React entry point
- `.claude/public/` - Static assets (cast.json data, images)
- `.claude/docs/` - Build output directory (configured via Vite)

## Development Commands

All commands should be run from the `.claude/` directory:

```bash
cd .claude
npm install          # Install dependencies
npm run dev          # Start development server (Vite)
npm run build        # Build for production (outputs to docs/)
npm run lint         # Run ESLint
npm run preview      # Preview production build
```

## Architecture

**React Application (v19):**
- Uses React 19 with the experimental React Compiler (babel-plugin-react-compiler)
- Styled with PicoCSS framework (@picocss/pico)
- Build tool: Vite with base path set to './' and output to 'docs/' directory

**Component Structure:**
- `App.jsx` - Root component managing state for cast members and modal display
  - Fetches cast data from `cast.json` on mount
  - Manages `memberInfo` state for modal display
  - Renders Nav, ListCast, and Modals components
- `Nav.jsx` - Navigation bar with logo, dropdown cast menu, and theme toggle
- `ListCast.jsx` - Grid layout of cast member thumbnails with tooltips
- `Modals.jsx` - Dialog modal for displaying detailed cast member information with navigation arrows
- `ToggleTheme.jsx` - Theme switcher component
- `InterfaceStyles.jsx` - Shared style definitions
- `icons/Arrow.jsx` - Arrow icon component with flip prop

**Data Flow:**
- Cast data is fetched from `public/cast.json`
- Cast members have properties: id, name, slug, bio
- State is managed at the App level and passed down via props
- User interactions (clicking thumbnails/nav items) trigger `onChoice` callbacks that update `memberInfo` state

## Repository Rules

This repository does not accept pull requests. All PRs will be closed. See CONTRIBUTING.md for details.
