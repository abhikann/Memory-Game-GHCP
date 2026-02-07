# Dark Mode Feature - Product Requirements Document

## Overview
Add a dark mode toggle to the Memory Game application that allows users to switch between light and dark themes for improved accessibility and user preference support.

## Objectives
- Enhance user experience by providing a dark theme option
- Improve accessibility for users who prefer dark mode
- Maintain visual consistency and readability in both themes
- Persist user's theme preference across sessions

## Functional Requirements

### 1. Theme Toggle UI
- Add a **dark mode toggle button** in the header (top-right corner)
- Button should display appropriate icon (☀️ for light mode, 🌙 for dark mode)
- Toggle should be easily accessible and not interfere with gameplay

### 2. Dark Mode Colors
Define new CSS variables for dark theme:
- **Primary background**: Dark gray/charcoal (~#1e1e1e)
- **Card back**: Lighter dark color (~#2d2d2d)
- **Card front**: Dark surface (~#121212)
- **Text color**: Light gray (~#e0e0e0)
- **Success/accent colors**: Adjusted for visibility on dark backgrounds
- **Controls panel**: Dark variant with subtle border

### 3. Theme Persistence
- Save user's theme preference to **localStorage** with key `memoryGameTheme`
- Load saved preference on page load
- Default to light mode if no preference is saved

### 4. Visual Consistency
- Ensure all UI elements have proper contrast ratios (WCAG AA minimum)
- Apply theme to:
  - Game grid and cards
  - Control panel
  - Modal dialog
  - Best scores section
  - All buttons

## Non-Functional Requirements
- Theme switching should be instant (no reload required)
- Accessibility: Maintain proper contrast ratios in both themes
- Performance: No noticeable lag when toggling theme
- Responsive: Theme toggle works on mobile and desktop

## Success Criteria
✓ Dark mode toggle button is visible and functional  
✓ All game elements properly styled in dark mode  
✓ User preference persists across sessions  
✓ Color contrast meets WCAG AA standards  
✓ No impact on game functionality or performance

## Implementation Details
- Add CSS variable overrides for dark theme in `html[data-theme="dark"]`
- Create theme initialization function using localStorage
- Add event listener to theme toggle button
- Update all hardcoded colors to use CSS variables
- Add smooth transitions for theme switching
