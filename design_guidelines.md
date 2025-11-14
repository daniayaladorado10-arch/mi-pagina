# Design Guidelines: Interactive Birthday Gift Website

## Design Approach
**Reference-Based with Custom Romantic Theme**: This is a highly personalized romantic gift application with an established emotional design language. The design prioritizes intimacy, warmth, and interactive engagement over conventional web patterns.

## Core Design Principles
1. **Emotional Connection**: Every element reinforces love and celebration
2. **Interactive Delight**: Canvas games, animations, and reveals create memorable experiences
3. **Progressive Disclosure**: Password protection and section-based navigation build anticipation
4. **Mobile-First Romance**: Intimate experience optimized for personal device viewing

## Typography System
- **Display/Headers**: Pacifico (cursive, romantic feel) - 3xl to 7xl sizes
- **Body Text**: Inter - weights 300, 400, 700, 900
- **Text Hierarchy**:
  - H1: 6xl (mobile) / 7xl (desktop) - Pacifico with text shadow
  - H2: 4xl - Pacifico, bold
  - Body: lg to xl - Inter
  - List items: lg with comfortable line-height

## Color Palette
Primary red-based romantic scheme:
- **Primary Vibrant**: #CC0000 (love-pink - intense red)
- **Primary Dark**: #8B0000 (love-red - crimson)
- **Background Dark**: #500000 (very dark red for contrast)
- **Accent**: White for text and borders
- **Backgrounds**: Gradient from #8B0000 to #CC0000 (135deg)

## Layout System
**Spacing**: Use Tailwind units of 2, 4, 6, and 8 for consistency (p-4, p-6, mb-4, gap-2, etc.)

**Section Structure**:
- Max-width: 800px centered containers
- Section padding: 2rem (p-8)
- Glassmorphism cards: `rgba(255, 255, 255, 0.15)` background with backdrop blur
- Border radius: 20px for sections, 15px for interactive elements
- Box shadows: `0 10px 30px rgba(0, 0, 0, 0.2)`

**Navigation**:
- Horizontal scrollable pill buttons
- White background with red text (inverted on hover)
- Pill-shaped (rounded-full)
- Responsive: horizontal scroll on mobile, centered row on desktop

## Component Library

### Login Screen
- Full viewport centered overlay
- Large emoji icon (8rem) with pulse animation
- Semi-transparent dark background with backdrop blur
- Password input centered, rounded
- Call-to-action button with hover state transition

### Navigation Pills
- White background, crimson text, vibrant red border
- Hover: vibrant red background, white text, glowing shadow
- Active: subtle scale transform (0.98)
- No-wrap text with horizontal scroll on mobile

### Content Sections
- Glassmorphic cards with rounded corners
- White/light borders (3px solid)
- Internal padding: p-4 to p-8
- Nested content with bg-white/30 for emphasis

### Interactive Canvas Elements
- 400x400px square canvases (300px height for cake)
- White 3px borders with 15px border radius
- Centered with auto margins
- Max-width 95% for mobile responsiveness

### Text Displays
- Long-form content: whitespace-pre-wrap for formatting
- Lists: left-aligned, decimal markers, comfortable spacing
- Glowing text for reveals: animated text-shadow between white and vibrant red

### Buttons
- Rounded-full pill shape
- Padding: px-8 py-3 for primary actions
- Transition all properties on hover
- Active state: scale(0.98)

## Interactive Elements

### Color Swatches (Drawing Section)
- 30x30px circular swatches
- 3px transparent border (white when selected)
- Scale transform on hover (1.1)
- White glow shadow when selected

### Canvas Tools
- Drawing canvas with color palette
- Birthday cake with clickable candle flames
- Puzzle pieces with drag-and-drop
- Balloon pop canvas

### Audio Player
- Native HTML5 controls
- White rounded-full container
- Max-width: sm, centered

## Animations (Minimal & Purposeful)
- **Pulse**: Login icon - scale 1 to 1.1 (2s infinite)
- **Glow**: Revealed text - text-shadow pulse (1.5s infinite alternate)
- **Hover transforms**: Scale and shadow transitions
- **Active press**: Scale down to 0.98

## Images
**Google Drive Integration**:
- Two main photo sections with romantic captions
- Full-width images with object-cover
- Rounded-lg corners with shadow-xl
- Error fallback to placeholder images
- Nested in white/30 background containers

**Image Placement**:
1. "Meomories" section - single featured photo with long-form text
2. "Más Momentos Felices" section - single featured photo with caption

## Accessibility
- Sufficient color contrast (white text on red backgrounds)
- Clear focus states on interactive elements
- Semantic HTML structure with sections
- Alt text for images
- Keyboard-navigable controls

## Responsive Behavior
- Navigation: horizontal scroll on mobile, centered on desktop
- Text sizes: scale from base to sm/md/lg breakpoints
- Canvas: max-width 95% on mobile, fixed 400px on desktop
- Section padding: responsive from p-4 to p-8
- Images: w-full with auto height, maintaining aspect ratio

## Special UX Patterns
- Password gate creates anticipation
- Section-based navigation reveals content progressively
- Interactive games reward engagement
- Personal messages create emotional peaks
- Audio adds intimate dimension beyond visual