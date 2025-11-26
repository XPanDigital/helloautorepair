# Website Design Plan: Hello Auto Repair

## Brand Identity
- **Core Concept**: Technical authority, precision, and reliability.
- **Visual Style**: High-end, "Dark Mode" native, cinematic, clean.
- **Color Palette**:
    - **Base**: `#080a09` (Deep Charcoal/Black)
    - **Accent**: `#f0060d` (Vibrant Red)
    - **Text**: `#F5F5F5` (Off-white)

## Layout & Content Strategy

### 1. Header / Navigation
- **Layout**: Fixed or sticky top bar with a glassmorphism effect (blur background).
- **Elements**:
    - **Left**: Modern, geometric logo (White text with a subtle red accent).
    - **Center**: Simplified menu (Services, About, Contact).
    - **Right**: Primary CTA Button.
- **Visuals**: Minimalist, plenty of negative space.
- **Copy**:
    - **CTA**: "Book Appointment"

### 2. Hero Section (First Impression)
- **Layout**: Full-screen height (100vh). Text vertically centered, aligned left or center.
- **Visuals**: High-resolution background image of a pristine engine bay or a sleek car silhouette in a dark garage with dramatic red rim lighting. Overlay a subtle gradient to ensure text readability.
- **Headlines**:
    - **Main**: "Expert Auto Repair You Can Trust."
    - **Sub**: "Precision diagnostics and professional care to keep you moving safely."
- **Interaction**: Subtle parallax effect on the background image.

### 3. Core Specializations (The "Engineering" Services)
- **Layout**: Two large, side-by-side cards (split screen or 50/50 grid).
- **Visuals**: High-contrast, close-up photography of mechanical parts (e.g., a piston or gear for Engine, a transmission assembly for Transmission). Dark overlay with hover effects that reveal more color/detail.
- **Content**:
    - **Card 1 (Engine)**:
        - **Headline**: "Engine Precision"
        - **Sub**: "Complete repair, swap, and performance tuning."
    - **Card 2 (Transmission)**:
        - **Headline**: "Transmission Systems"
        - **Sub**: "Expert rebuilds and maintenance for smooth shifting."

### 4. Comprehensive Care (Service Grid)
- **Layout**: A clean 3-column grid.
- **Visuals**: Minimalist line icons (white or red) for each service. Dark card background (`#111312`) with a subtle border or glow on hover.
- **Headlines**: "Total Vehicle Care"
- **Grid Items**:
    - **Diesel Mechanics**: "Heavy-duty expertise."
    - **Oil Change & Maintenance**: "Routine care for longevity."
    - **Brake Services**: "Safety-critical inspections and repair."
    - **A/C Repair**: "Climate control comfort."
    - **Auto Body Shop**: "Paint & Collision restoration."

### 5. The Trust Proof (Why Us)
- **Layout**: Horizontal band with 3 distinct columns/icons.
- **Visuals**: Simple, robust icons (Shield, Microchip, Handshake).
- **Headlines**: "Why Drivers Choose Us"
- **Points**:
    - **Warranty**: "Guaranteed Workmanship"
    - **Technology**: "Advanced Diagnostics"
    - **Transparency**: "Honest Pricing"

### 6. Footer
- **Layout**: 4-column layout (Brand, Contact, Hours, Map).
- **Visuals**: Darker background than the body (`#050605`). Thin red line separating it from the main content.
- **Content**:
    - Address, Phone, Email.
    - Embedded Google Map (Grayscale style to match theme).
    - Operating Hours.
    - Social Links.

## Technical Implementation Notes
- **Framework**: Vite + Vanilla CSS (for performance and control).
- **Typography**: 'Inter' or 'Outfit' (Google Fonts) for a modern, geometric look.
- **Animations**: CSS transitions for hover states, IntersectionObserver for fade-in elements on scroll.
