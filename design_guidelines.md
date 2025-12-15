# Design Guidelines: Aradhya's Birthday Proposal Experience

## Design Approach
**Romantic Interactive Storytelling** - This is a deeply personal, emotional journey that builds anticipation through visual storytelling. Draw inspiration from premium wedding websites (The Knot, Joy), romantic brands (Tiffany & Co.), and cinematic love story aesthetics. Every interaction should feel intimate, elegant, and magical.

## Core Design Principles
1. **Emotional Progression**: Each section builds anticipation toward the proposal moment
2. **Intimate Elegance**: Sophisticated but warm, never cold or corporate
3. **Photo-First Design**: Memories are the heart of the experience
4. **Smooth Storytelling**: Seamless flow between sections with gentle transitions

## Typography
- **Primary Font**: Playfair Display (elegant serif for headlines, romantic tone)
- **Secondary Font**: Inter (clean sans-serif for body text, readability)
- **Hierarchy**:
  - Hero Headlines: 4xl to 6xl, Playfair Display, font-bold
  - Section Titles: 3xl to 4xl, Playfair Display, font-semibold
  - Romantic Messages: 2xl, Playfair Display italic, font-light
  - Body Text: base to lg, Inter, font-normal
  - Captions: sm, Inter, font-light italic

## Layout System
**Spacing Units**: Use Tailwind units of 4, 8, 12, 16, 24 (p-4, m-8, gap-12, etc.)
- Section padding: py-16 to py-24 on desktop, py-12 on mobile
- Container max-width: max-w-6xl for standard content, max-w-4xl for text-focused sections
- Grid gaps: gap-8 for photo galleries, gap-12 for feature sections

## Component Library

### Hero Section (Full-Screen Experience)
- Height: min-h-screen with centered content
- Romantic hero image background (couple photo or romantic scenery) with subtle overlay
- Centered text: "Happy Birthday Aradhya" with decorative elements
- Subtitle: Personal message from Jeet
- Scroll indicator with gentle pulse animation
- Blurred background on any text/buttons overlaying image

### Memory Timeline/Gallery
- Masonry grid layout (2 columns mobile, 3-4 columns desktop)
- Photo cards with hover lift effect (translateY)
- Caption overlay on hover with date and memory description
- Lightbox for full-size image viewing
- Chronological or thematic organization

### Countdown/Reveal Section
- Centered countdown timer with large elegant numbers
- Decorative frame around timer
- Animated number transitions
- Revealing message when countdown completes

### Message Sections
- Alternating left/right image-text layouts
- Full-width photo backgrounds with text overlays for key moments
- Quote-style formatting for personal messages
- Heart or decorative icons as section dividers

### Proposal Reveal
- Full-screen dramatic entrance
- Center-stage proposal text with animated reveal
- Particle effects (hearts, sparkles) on reveal
- Interactive "Yes" button (no "No" option needed!)
- Confetti celebration on acceptance

### Music Player
- Fixed bottom-right corner, unobtrusive
- Simple play/pause control
- Song title display
- Soft background blur, semi-transparent

### Navigation
- Fixed transparent header on scroll with backdrop blur
- Minimal hamburger menu on mobile
- Section anchors for smooth scrolling
- Progress indicator showing journey completion

## Animations & Interactions
**Use Sparingly for Maximum Impact:**
- Fade-in on scroll for text sections (subtle, once)
- Gentle hover lift on photo cards (translateY -2)
- Smooth page transitions between sections
- Dramatic entrance animation for proposal reveal only
- Confetti burst on proposal acceptance
- All animations: duration-500 to duration-700, ease-in-out

## Images
**Image Strategy**: This is a photo-centric experience

### Required Images:
1. **Hero Image**: Romantic couple photo or beautiful romantic scenery (sunset, flowers, meaningful location). Full-screen background with subtle dark overlay for text readability.

2. **Memory Gallery**: 12-20 photos showing:
   - First meeting/early dates
   - Special moments together
   - Travel/adventures
   - Candid happy moments
   - Recent memories
   - Each with date and short caption

3. **Section Backgrounds**: 2-3 full-width romantic images for message sections (nature, romantic settings, meaningful places)

4. **Decorative Elements**: Hearts, sparkles, floral accents as SVG icons from Lucide React

### Image Treatment:
- All photos: rounded-lg (8px) or rounded-xl (12px)
- Subtle shadow: shadow-lg
- Aspect ratios: aspect-square for gallery, aspect-video for backgrounds
- Lazy loading for performance

## Responsive Behavior
- Mobile-first approach essential (she may view on phone first)
- Single column on mobile, multi-column on desktop
- Touch-friendly interactions (larger tap targets)
- Optimized image sizes for mobile data
- Smooth scrolling performance

## Special Features
- Auto-play background music (with user control)
- Confetti animation library for celebration moments
- Smooth scroll behavior between sections
- Share button to save/share the moment after acceptance
- Download/save memories option

## Accessibility
- High contrast text on image backgrounds
- Focus states on all interactive elements
- Keyboard navigation support
- Semantic HTML structure
- Alt text for all meaningful images

This design creates an unforgettable romantic journey that celebrates Aradhya while building to Jeet's heartfelt proposal. Every element serves the emotional narrative.