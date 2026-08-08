---
name: Craftsman Modern
colors:
  surface: '#fbf9f8'
  surface-dim: '#dbd9d9'
  surface-bright: '#fbf9f8'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f5f3f3'
  surface-container: '#efeded'
  surface-container-high: '#eae8e7'
  surface-container-highest: '#e4e2e2'
  on-surface: '#1b1c1c'
  on-surface-variant: '#574237'
  inverse-surface: '#303030'
  inverse-on-surface: '#f2f0f0'
  outline: '#8b7265'
  outline-variant: '#dec1b1'
  surface-tint: '#9a4600'
  primary: '#9a4600'
  on-primary: '#ffffff'
  primary-container: '#f57c23'
  on-primary-container: '#592600'
  inverse-primary: '#ffb68c'
  secondary: '#555f6a'
  on-secondary: '#ffffff'
  secondary-container: '#d9e4f0'
  on-secondary-container: '#5b6570'
  tertiary: '#5d5f5f'
  on-tertiary: '#ffffff'
  tertiary-container: '#9d9e9e'
  on-tertiary-container: '#343536'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#ffdbc9'
  primary-fixed-dim: '#ffb68c'
  on-primary-fixed: '#321200'
  on-primary-fixed-variant: '#753400'
  secondary-fixed: '#d9e4f0'
  secondary-fixed-dim: '#bdc8d4'
  on-secondary-fixed: '#131d25'
  on-secondary-fixed-variant: '#3e4852'
  tertiary-fixed: '#e2e2e2'
  tertiary-fixed-dim: '#c6c6c7'
  on-tertiary-fixed: '#1a1c1c'
  on-tertiary-fixed-variant: '#454747'
  background: '#fbf9f8'
  on-background: '#1b1c1c'
  surface-variant: '#e4e2e2'
typography:
  headline-xl:
    fontFamily: Hanken Grotesk
    fontSize: 48px
    fontWeight: '800'
    lineHeight: 56px
    letterSpacing: -0.02em
  headline-xl-mobile:
    fontFamily: Hanken Grotesk
    fontSize: 32px
    fontWeight: '800'
    lineHeight: 38px
    letterSpacing: -0.01em
  headline-lg:
    fontFamily: Hanken Grotesk
    fontSize: 32px
    fontWeight: '700'
    lineHeight: 40px
  headline-md:
    fontFamily: Hanken Grotesk
    fontSize: 24px
    fontWeight: '700'
    lineHeight: 32px
  body-lg:
    fontFamily: Inter
    fontSize: 18px
    fontWeight: '400'
    lineHeight: 28px
  body-md:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  label-bold:
    fontFamily: Hanken Grotesk
    fontSize: 14px
    fontWeight: '700'
    lineHeight: 20px
    letterSpacing: 0.05em
  label-sm:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: '500'
    lineHeight: 16px
rounded:
  sm: 0.125rem
  DEFAULT: 0.25rem
  md: 0.375rem
  lg: 0.5rem
  xl: 0.75rem
  full: 9999px
spacing:
  base: 8px
  section-padding-desktop: 80px
  section-padding-mobile: 40px
  gutter: 24px
  container-max-width: 1200px
---

## Brand & Style

This design system is built for a premium carpentry and furniture brand that balances traditional craftsmanship with modern engineering precision. The brand personality is authoritative, reliable, and meticulously organized. 

The visual style is **Corporate / Modern** with a touch of **Industrial Minimalism**. It uses high-contrast typography and a structured grid to convey professional stability. The use of deep charcoal backgrounds paired with a vibrant orange accent creates a sense of "premium utility"—evoking the feeling of high-end tools and architectural blueprints.

The UI should feel:
- **Precise:** Every element aligned to a rigorous grid.
- **Durable:** Using solid blocks of color and substantial stroke weights.
- **Inviting:** Warm accents and lifestyle photography soften the technical industrial base.

## Colors

The palette is anchored by a deep, desaturated navy-charcoal that provides a more sophisticated alternative to pure black.

- **Primary (Craft Orange):** Used for primary calls to action, highlights, and active states. It represents the energy of creation and the warmth of wood.
- **Secondary (Charcoal Slate):** Used for headers, hero sections, and deep footers. It provides the "professional" weight of the brand.
- **Tertiary (Dust White):** A slightly warm off-white used for section backgrounds to prevent eye strain and maintain a tactile feel.
- **Neutral (Steel Gray):** Used for body text and secondary information.

In dark mode contexts (like the hero or footer), text should always be white or high-contrast light gray.

## Typography

The system utilizes **Hanken Grotesk** for headings to project a contemporary, engineered feel. Its sharp terminals and geometric construction mirror the precision of custom cabinetry. **Inter** is used for body copy to ensure maximum legibility and a clean, utilitarian aesthetic.

- **Headlines:** Use tight letter-spacing for large displays to create a high-impact, editorial look.
- **Labels:** Use uppercase for small UI labels (like "DISEÑO • PRECISIÓN • CALIDAD") to add a professional, stamped-blueprint quality.
- **Hierarchy:** Maintain a clear distinction between the "Craft Orange" headings and the dark body text to guide the user's eye through the service funnel.

## Layout & Spacing

The layout follows a **Fixed Grid** model on desktop, centering content within a 1200px container. This mimics the structured nature of furniture design.

- **Grid:** A 12-column system is used for desktop. Cards typically span 4 columns (3-up) or 6 columns (2-up).
- **Rhythm:** An 8px base unit governs all padding and margins. 
- **Section Breaks:** Large vertical gaps (80px+) are used to separate service phases and project galleries, giving the content "room to breathe" like a well-spaced showroom.
- **Mobile:** On mobile, the layout collapses to a single column with 20px side margins. All interactive elements must maintain a minimum 48px hit area.

## Elevation & Depth

This design system avoids heavy shadows in favor of **Tonal Layers** and **Low-Contrast Outlines**.

- **Surface Tiers:** Use Charcoal Slate for high-level "Hero" or "Call to Action" blocks. Use Dust White for secondary content areas.
- **Cards:** Cards use a subtle 1px border (`#E0E0E0`) rather than a shadow to maintain a flat, architectural feel. On hover, a very soft, diffused shadow (0px 4px 20px rgba(0,0,0,0.05)) may be used to indicate interactivity.
- **Sticky Elements:** The header uses a solid background with a thin bottom border to maintain a sense of physical permanence as the user scrolls.

## Shapes

The shape language is **Soft** (Level 1). While the brand is about precision, slightly rounded corners (4px to 8px) make the digital interface feel approachable and modern rather than "sharp" or "dangerous."

- **Standard Elements:** 4px radius for input fields and small buttons.
- **Large Components:** 8px radius for cards and hero buttons.
- **Pills:** Used exclusively for tags or status indicators (e.g., "En proceso") to contrast against the otherwise rectilinear layout.

## Components

### Buttons
- **Primary:** Solid Craft Orange background with White text. Bold weight. Large padding (16px vertical, 32px horizontal) for a "touch-friendly" industrial feel.
- **Secondary:** Transparent background with a 2px Charcoal or Orange border. 
- **Icon Integration:** Use simple chevron icons (→) in buttons to suggest movement and progress.

### Sticky Header
- High-contrast white background.
- Compact height (72px) with a persistent "Quote" button in the top right to drive conversion.
- Typography should be `label-bold` for navigation links.

### Project Cards
- Full-bleed imagery at the top.
- 16px internal padding for the text area.
- Content includes the project title in `headline-md` and a small sub-label for the category.

### Step Indicators
- Large, circular numbers in Craft Orange.
- Connected by dotted lines to represent a sequence or a "blueprint" path.

### Input Fields
- Solid light gray background (`#F9F9F9`) with a 1px border.
- 12px padding. 
- Focused state: 2px Craft Orange border.

### Testimonial Cards
- Subtle background tint (Dust White).
- Centered or left-aligned typography with a signature/avatar at the bottom for social proof.