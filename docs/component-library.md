# Component Library Documentation

## Available Components

### 1. Navigation

**File**: `src/components/Navigation.tsx`

Features:
- Fixed header with scroll detection
- Desktop and mobile navigation
- Smooth transitions
- Logo and brand
- CTA button
- Mobile hamburger menu

Usage:
```tsx
import Navigation from '@components/Navigation'

// Automatically included in App layout
```

### 2. Footer

**File**: `src/components/Footer.tsx`

Features:
- Multi-section layout
- Social media links
- Company information
- Legal links
- Current year display
- Responsive grid

Usage:
```tsx
import Footer from '@components/Footer'

// Automatically included in App layout
```

## Reusable Utilities

### Animation Hooks

#### useScrollReveal
```tsx
const ref = useScrollReveal()

<div ref={ref} className="animate">
  Content
</div>
```

#### useParallax
```tsx
const ref = useParallax(speed = 0.5)

<div ref={ref}>
  Parallax content
</div>
```

#### useInView
```tsx
const { ref, isVisible } = useInView()

<div ref={ref}>
  {isVisible && <Animation />}
</div>
```

### Animation Variants

All variants exported from `src/utils/animations.ts`:
- `fadeInVariants`
- `slideUpVariants`
- `slideDownVariants`
- `slideLeftVariants`
- `slideRightVariants`
- `scaleInVariants`
- `rotateInVariants`
- `staggerContainer`
- `containerVariants`

### Helper Functions

From `src/utils/helpers.ts`:
- `delay(ms)` - Delay execution
- `smoothScrollTo(elementId)` - Smooth scroll
- `isMobileDevice()` - Device detection
- `getViewportDimensions()` - Viewport size
- `clamp(value, min, max)` - Value clamping
- `lerp(start, end, amount)` - Linear interpolation
- `formatNumber(num)` - Number formatting
- `debounce(func, delay)` - Function debounce
- `throttle(func, limit)` - Function throttle

## Tailwind Classes

### Custom Components
- `btn-primary` - Primary button style
- `btn-secondary` - Secondary button style
- `card-base` - Base card style
- `gradient-text` - Gradient text effect
- `section-padding` - Section padding responsive

### Animations
- `animate-fadeIn` - Fade in animation
- `animate-slideUp` - Slide up animation
- `animate-slideDown` - Slide down animation
- `animate-slideLeft` - Slide left animation
- `animate-slideRight` - Slide right animation

## Page Components

### Home Page
- Hero section with animated background
- Features grid with icons
- Services showcase
- Statistics display
- Call-to-action section

### About Page
- Story section
- Core values showcase
- Timeline visualization
- Team members grid

### Services Page
- Service cards with features
- Process visualization
- Why choose us section

### Portfolio Page
- Project grid with filtering
- Category-based filtering
- Statistics showcase

### Contact Page
- Contact information
- Contact form with validation
- Business hours display

## Creating New Components

### Template
```tsx
import React from 'react'
import { motion } from 'framer-motion'
import { fadeInUp, containerVariants } from '@utils/animations'

interface ComponentProps {
  // Props here
}

export default function Component({ }: ComponentProps) {
  return (
    <motion.div
      variants={containerVariants}
      initial="hidden"
      whileInView="visible"
      viewport={{ once: true }}
      className="..."
    >
      {/* Content */}
    </motion.div>
  )
}
```

### Best Practices
1. Use Framer Motion for all animations
2. Import variants from utils
3. Use TypeScript interfaces for props
4. Keep components focused and reusable
5. Add proper accessibility (alt text, ARIA labels)
6. Use Tailwind for styling
7. Test responsive behavior
8. Document complex logic

## Styling Guidelines

### Class Organization
```tsx
className="
  // Layout
  flex flex-col gap-4

  // Spacing
  p-8 mb-6

  // Typography
  text-lg font-semibold

  // Colors
  text-accent-900 bg-white

  // Responsive
  md:grid-cols-2 lg:grid-cols-3

  // States
  hover:shadow-lg transition-shadow
"
```

### Responsive Prefixes
- `sm:` - 640px+
- `md:` - 768px+
- `lg:` - 1024px+
- `xl:` - 1280px+
- `2xl:` - 1536px+

## Form Components

### Basic Input
```tsx
<input
  type="text"
  className="w-full px-4 py-3 border border-accent-200 rounded-lg 
             focus:outline-none focus:border-primary-500 
             focus:ring-2 focus:ring-primary-200 transition-all"
/>
```

### Select
```tsx
<select className="w-full px-4 py-3 border border-accent-200 rounded-lg 
                   focus:outline-none focus:border-primary-500 
                   focus:ring-2 focus:ring-primary-200 transition-all">
  <option>Option 1</option>
</select>
```

### Textarea
```tsx
<textarea
  rows={6}
  className="w-full px-4 py-3 border border-accent-200 rounded-lg 
             focus:outline-none focus:border-primary-500 
             focus:ring-2 focus:ring-primary-200 transition-all resize-none"
/>
```

## Performance Tips

1. Use `once: true` for scroll animations (trigger only once)
2. Implement code splitting for routes
3. Lazy load images with `loading="lazy"`
4. Use `will-change` sparingly
5. Avoid animating many elements simultaneously
6. Test performance on real devices
7. Monitor bundle size
8. Use CSS animations for simple effects

## Accessibility Checklist

- [ ] Color contrast meets WCAG AA standards
- [ ] Focus states are visible
- [ ] Keyboard navigation works
- [ ] Semantic HTML used
- [ ] Alt text on images
- [ ] ARIA labels where needed
- [ ] Respect `prefers-reduced-motion`
- [ ] Form labels associated with inputs
- [ ] Proper heading hierarchy
- [ ] Links are descriptive
