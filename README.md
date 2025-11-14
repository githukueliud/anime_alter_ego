# Anime Alter Ego - Mobile App Design

A mobile application that transforms your photos into unique anime-style characters using AI.

## Overview

Anime Alter Ego is an Android app built with Kotlin and Jetpack Compose that lets users create personalized anime character avatars. Users can choose to become either a heroic defender or a menacing villain, with extensive customization options for every aspect of their character.

## Design Screens

This repository contains the complete UI/UX design mockups for the mobile application. The designs showcase the user journey from onboarding through character creation and gallery management.

### Screen Flow

**1. Onboarding & Introduction**
   - Welcome screen introducing the "Anime-You" concept
   - Explains the transformation process
   - Call-to-action to start the journey

**2. Path Selection**
   - Choose between Hero or Villain character types
   - "Heroic Defender" - Forge a path of light, protect the innocent
   - "Menacing Villain" - Embrace the shadows, rule with power
   - Visual representation of each path choice

**3. Character Creation**
   - Photo capture or upload interface
   - Face positioning guide for optimal results
   - Camera and gallery selection options
   - Real-time face detection feedback

**4. Character Customization**
   - Multiple customization tabs: Face, Eyes, Hair, Outfit, Accessories
   - Face shape selection (Sharp, Rounded, Square)
   - Skin tone adjustment slider
   - Eye styles with special effects
   - Hairstyle variations with color options
   - Outfit selection based on character type
   - Accessories and extras for personalization
   - Live preview of character changes

**5. Alter Ego Customization**
   - Advanced customization interface
   - Toggle between Hero and Villain modes
   - Detailed attribute editing
   - Save and share functionality

**6. Gallery Management**
   - Organized collection view
   - Separate tabs for Heroes and Villains
   - Character cards with thumbnails and names
   - Empty state with call-to-action
   - Profile information and stats

### Design Features

**Color Scheme**
- Dark theme with deep purple-black backgrounds (#1A0A1F)
- Vibrant pink accent color (#FF0080) for primary actions
- High contrast for accessibility
- Gradient overlays and effects

**Typography**
- Clear hierarchy with distinct heading and body text sizes
- High legibility on dark backgrounds
- Modern sans-serif font family

**UI Components**
- Rounded corner cards and containers
- Pill-shaped buttons with clear states
- Smooth transitions and animations
- Tab-based navigation for content organization
- Grid layout for gallery view

**Interactions**
- Swipeable image carousel
- Slider controls for continuous adjustments
- Toggle switches for binary options
- Long-press for additional actions
- Pull-to-refresh for syncing

## Tech Stack

**Mobile App**
- Kotlin
- Jetpack Compose
- Material 3 Design
- Hilt for dependency injection
- Coil for image loading
- CameraX for photo capture
- Room Database for local storage

**Backend**
- Spring Boot
- PostgreSQL
- AWS S3 for image storage
- Google Gemini Pro API for AI generation

**DevOps**
- GitHub Actions for CI/CD
- Docker containers
- AWS infrastructure

## Design Principles

1. **User-Friendly Flow** - Intuitive step-by-step process from photo to character
2. **Visual Feedback** - Clear indication of selections and progress
3. **Customization Depth** - Extensive options without overwhelming the user
4. **Performance** - Smooth animations and responsive interactions
5. **Accessibility** - High contrast, clear labels, and proper touch targets

## Getting Started

These designs serve as the blueprint for the mobile app development. The actual implementation uses Jetpack Compose to bring these screens to life with native Android performance.

To view the full design specifications and export assets, refer to the design files in the `/designs` directory.

## License

MIT License - See LICENSE file for details