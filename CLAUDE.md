# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview
This is a Docker training application project designed to create a comprehensive, single-page HTML application for teaching Docker concepts progressively. The application should function as a premium training platform with module-based learning, interactive command examples, and progress tracking.

## Architecture
The project consists of a single HTML file with embedded CSS and JavaScript that provides:
- 8 training modules covering Docker fundamentals through advanced concepts
- Module-based progression system with step-by-step lessons
- Interactive command boxes with copy functionality
- Progress tracking using browser localStorage
- Dark/light theme support
- Responsive design for desktop and tablet

## Key Implementation Requirements

### Module Structure
The training content is organized into 8 modules:
1. Environment Setup & Basics - Docker installation and basic commands
2. Working with Images - Dockerfile creation and image building
3. Container Management - Port mapping, environment variables, debugging
4. Data Persistence - Volumes, bind mounts, backup strategies
5. Docker Compose Basics - Multi-container applications
6. Advanced Compose - Networks, scaling, production configs
7. Production Patterns - Health checks, security, multi-stage builds
8. Troubleshooting & Debugging - Common errors, performance monitoring

### Technical Features to Implement
- Local storage for progress persistence
- Syntax highlighting for code blocks (consider using Prism.js or similar)
- Copy-to-clipboard functionality for commands
- Search functionality across all modules
- Export/import progress feature
- Keyboard shortcuts for navigation

### UI/UX Guidelines
- Professional design with both dark and light themes
- Sidebar navigation showing module structure and progress
- Command boxes with distinct styling and copy buttons
- Visual progress indicators and completion badges
- Smooth animations and transitions
- Mobile-friendly responsive layout

### Code Examples
All Docker examples should be practical and enterprise-focused, not just hello-world containers. Include real-world scenarios like:
- Web application deployment
- Database containerization
- API service orchestration
- Microservices architecture patterns

## Development Commands
Since this is a single HTML file project:
- Open `index.html` (or main HTML file) directly in a browser for testing
- Use browser developer tools for debugging JavaScript
- Test localStorage functionality in incognito/private mode for clean state

## Testing Approach
- Verify all command copy buttons work correctly
- Test progress persistence across browser sessions
- Ensure responsive design works on various screen sizes
- Validate that module progression logic functions properly
- Test dark/light theme switching