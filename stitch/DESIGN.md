---
name: Neon Kinetic
colors:
  surface: '#131315'
  surface-dim: '#131315'
  surface-bright: '#39393b'
  surface-container-lowest: '#0e0e10'
  surface-container-low: '#1c1b1d'
  surface-container: '#201f21'
  surface-container-high: '#2a2a2c'
  surface-container-highest: '#353437'
  on-surface: '#e5e1e4'
  on-surface-variant: '#b9cacb'
  inverse-surface: '#e5e1e4'
  inverse-on-surface: '#313032'
  outline: '#849495'
  outline-variant: '#3b494b'
  surface-tint: '#00dbe9'
  primary: '#dbfcff'
  on-primary: '#00363a'
  primary-container: '#00f0ff'
  on-primary-container: '#006970'
  inverse-primary: '#006970'
  secondary: '#d1bcff'
  on-secondary: '#3c0090'
  secondary-container: '#7000ff'
  on-secondary-container: '#ddcdff'
  tertiary: '#fff3f3'
  on-tertiary: '#67001d'
  tertiary-container: '#ffcdd0'
  on-tertiary-container: '#be003d'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#7df4ff'
  primary-fixed-dim: '#00dbe9'
  on-primary-fixed: '#002022'
  on-primary-fixed-variant: '#004f54'
  secondary-fixed: '#e9ddff'
  secondary-fixed-dim: '#d1bcff'
  on-secondary-fixed: '#23005b'
  on-secondary-fixed-variant: '#5700c9'
  tertiary-fixed: '#ffdadb'
  tertiary-fixed-dim: '#ffb2b8'
  on-tertiary-fixed: '#40000f'
  on-tertiary-fixed-variant: '#91002d'
  background: '#131315'
  on-background: '#e5e1e4'
  surface-variant: '#353437'
typography:
  display:
    fontFamily: Space Grotesk
    fontSize: 48px
    fontWeight: '700'
    lineHeight: '1.1'
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Space Grotesk
    fontSize: 32px
    fontWeight: '600'
    lineHeight: '1.2'
  headline-lg-mobile:
    fontFamily: Space Grotesk
    fontSize: 24px
    fontWeight: '600'
    lineHeight: '1.2'
  headline-md:
    fontFamily: Space Grotesk
    fontSize: 20px
    fontWeight: '500'
    lineHeight: '1.4'
  body-lg:
    fontFamily: Inter
    fontSize: 18px
    fontWeight: '400'
    lineHeight: '1.6'
  body-md:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.6'
  label-caps:
    fontFamily: JetBrains Mono
    fontSize: 12px
    fontWeight: '700'
    lineHeight: '1'
    letterSpacing: 0.1em
  status-number:
    fontFamily: Space Grotesk
    fontSize: 14px
    fontWeight: '700'
    lineHeight: '1'
rounded:
  sm: 0.125rem
  DEFAULT: 0.25rem
  md: 0.375rem
  lg: 0.5rem
  xl: 0.75rem
  full: 9999px
spacing:
  unit: 4px
  gutter: 16px
  margin-mobile: 16px
  margin-desktop: 32px
  panel-padding: 20px
---

## Brand & Style
The design system is engineered for high-performance gaming environments where immersion is paramount. The brand personality is technical, precise, and energetic, aimed at a core gaming audience that values speed and visual clarity.

The aesthetic blends **Minimalism** with **Glassmorphism**. By stripping away unnecessary chrome, we allow the game canvas to remain the focal point. Depth is established through translucent layers and high-frequency neon accents that simulate a heads-up display (HUD). The interface should feel like a digital overlay—lightweight, responsive, and integrated into the gaming experience rather than sitting on top of it.

## Colors
The palette is built on a "Void and Voltage" philosophy. The foundation is a deep, obsidian charcoal that prevents eye strain during long sessions and provides maximum contrast for active elements.

- **Primary (Electric Cyan):** Used for critical actions, active states, and primary progress indicators. This color should appear to "glow" against the dark background.
- **Secondary (Proton Purple):** Reserved for experience points, leveling, or rare item states.
- **Tertiary (Neon Rose):** Used exclusively for health depletion, alerts, or destructive actions.
- **Neutrals:** A scale of desaturated charcoals. Use higher brightness neutrals only for borders and subtle surface differentiation.

## Typography
The typography strategy prioritizes immediate data recognition. **Space Grotesk** provides a technical, futuristic edge for headings, while **Inter** ensures that chat logs and item descriptions remain highly legible. 

For technical data, such as coordinates, frame rates, or keybindings, **JetBrains Mono** is utilized to provide a "system-level" feel. All labels should lean toward uppercase styling with increased letter spacing to mimic military-grade instrumentation.

## Layout & Spacing
This design system utilizes a **No Grid** layout for the main game HUD, relying instead on "Safe Zones" and anchor points (Top-Left, Bottom-Right). For menu systems and settings, a **12-column fluid grid** is used.

- **The Canvas:** Always occupies 100% of the viewport.
- **HUD Elements:** Anchored to the corners with a minimum 32px margin from the screen edge on desktop.
- **Rhythm:** All spacing must be multiples of 4px to maintain a sharp, mathematical alignment consistent with technical software.
- **Mobile Reflow:** On mobile devices, HUD elements move to the bottom third of the screen to accommodate thumb-zones, while the top area is reserved for status bars.

## Elevation & Depth
Depth is created through **Glassmorphism** and light-source simulation rather than traditional shadows.

- **Surfaces:** Use a background blur (12px to 20px) with a semi-transparent dark fill (40-60% opacity). 
- **Borders:** Panels should have a 1px solid border. Use a "top-light" effect where the top and left borders are slightly brighter than the bottom and right.
- **Glows:** Primary buttons and active status indicators should use a `drop-shadow` with a blur radius of 15px, matching the element's hex color at 30% opacity to simulate a neon emission.
- **Layering:** Level 1 is the game canvas; Level 2 is the HUD; Level 3 is modal overlays and tooltips.

## Shapes
The shape language is "Aggressive Softness." Elements use a small **0.25rem (4px)** radius to feel modern and premium without appearing bubbly or childish. 

- **Clipped Corners:** For decorative panels or high-impact buttons, use a 45-degree clipped corner (8px) on the top-right or bottom-left to reinforce the sci-fi/gaming aesthetic.
- **Interactive States:** On hover, borders should transition from a subtle neutral to a full primary neon stroke.

## Components
- **Buttons:** Primary buttons are solid Electric Cyan with black text. Secondary buttons use the Glassmorphism style with a Cyan border. Use a "scanline" CSS pattern overlay on hover for extra texture.
- **Chips/Badges:** Use JetBrains Mono for text. Backgrounds should be highly transparent with a high-contrast border.
- **Input Fields:** Bottom-border only or very thin 1px ghost outlines. The focus state must trigger a full-box glow.
- **Progress Bars:** Segmented bars (e.g., 10 individual blocks) are preferred over a smooth continuous fill to represent health or energy.
- **Status Indicators:** Small circular pips. Pulsing animations should be used for "Live" or "Active" states.
- **Cards:** Use a "Glass-Dark" preset: `backdrop-filter: blur(12px)`, `background: rgba(10, 10, 12, 0.7)`.