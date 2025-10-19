# Copilot Instructions for DI Grow Flashcards

## Project Overview
This repository contains an interactive HTML flashcard application for D.I. Grow Fertilizer, a liquid organic foliar fertilizer product by Dynapharm. The application helps users learn about the product through an engaging flip-card interface.

## Repository Structure
- `di_grow_flashcards.html` - Main flashcard application (HTML, CSS, and JavaScript)
- `README.md` - Brief project description

## Technology Stack
- Pure HTML5
- CSS3 with animations and transformations
- Vanilla JavaScript (minimal, uses inline event handlers)

## Coding Standards and Guidelines

### HTML
- Use semantic HTML5 elements
- Use consistent indentation (currently 4 spaces)
- Keep inline styles minimal; prefer CSS in `<style>` blocks
- Ensure accessibility with proper `lang` attributes and meta tags

### CSS
- Use flexbox for responsive layouts
- Maintain consistent color scheme:
  - Primary green: `#4CAF50` (for card fronts)
  - White background: `#ffffff` (for card backs)
  - Background: `#f0f0f0`
- Use CSS transforms for card flip animations
- Ensure responsive design with appropriate viewport settings

### JavaScript
- Keep JavaScript minimal and focused
- Use inline event handlers for simple interactions
- Prefer vanilla JavaScript over frameworks for this lightweight application

## Content Guidelines
- Each flashcard should have a clear question on the front
- Answers should be concise but informative
- Maintain consistent card dimensions (300px × 200px)
- Use appropriate padding and margins for readability

## Design Principles
- Mobile-first responsive design
- Clean, professional appearance
- Smooth animations (0.6s transition for card flips)
- Good contrast for readability
- Shadow effects for depth (box-shadow)

## When Making Changes
1. Preserve the existing card flip functionality
2. Maintain the visual consistency across all cards
3. Test on different screen sizes
4. Ensure all cards remain interactive
5. Keep the codebase simple and maintainable

## Product Information
The flashcards cover information about:
- D.I. Grow fertilizer types (Green and Red)
- Product benefits for plants and livestock
- Application methods
- Geographic distribution
- Manufacturer details

When adding new cards or content, ensure accuracy and consistency with existing product information.
