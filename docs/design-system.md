# Xyzon Website - Design System

## Color Palette

### Primary Colors
```
primary-50:   #f0f9ff
primary-100:  #e0f2fe
primary-200:  #bae6fd
primary-300:  #7dd3fc
primary-400:  #38bdf8
primary-500:  #0ea5e9  (Main Brand Color)
primary-600:  #0284c7
primary-700:  #0369a1
primary-800:  #075985
primary-900:  #0c3d66
```

### Accent Colors
```
accent-50:    #f8fafc
accent-100:   #f1f5f9
accent-200:   #e2e8f0
accent-300:   #cbd5e1
accent-400:   #94a3b8
accent-500:   #64748b
accent-600:   #475569
accent-700:   #334155
accent-800:   #1e293b
accent-900:   #0f172a
```

### Semantic Colors
- Success: `#10b981`
- Warning: `#f59e0b`
- Error: `#ef4444`
- Info: `#3b82f6`

## Typography

### Font Families
- **Display**: Poppins (600, 700, 800 weights)
  - Used for: Headings, titles, brand text
- **Body**: Inter (300, 400, 500, 600, 700 weights)
  - Used for: Body text, UI elements

### Font Sizes
```
xs:   0.75rem    (12px)
sm:   0.875rem   (14px)
base: 1rem       (16px)
lg:   1.125rem   (18px)
xl:   1.25rem    (20px)
2xl:  1.5rem     (24px)
3xl:  1.875rem   (30px)
4xl:  2.25rem    (36px)
5xl:  3rem       (48px)
6xl:  3.75rem    (60px)
```

### Line Heights
- Tight: 1.2
- Normal: 1.5
- Relaxed: 1.75
- Loose: 2

## Component Library

### Buttons

#### Primary Button
```tsx
<button className="btn-primary">
  Action
</button>
```
- Background: Primary 500
- Text: White
- Hover: Primary 600 with shadow
- Active: Scale 95%

#### Secondary Button
```tsx
<button className="btn-secondary">
  Action
</button>
```
- Background: Accent 100
- Text: Accent 900
- Hover: Accent 200 with shadow

### Cards

#### Base Card
```tsx
<div className="card-base p-8">
  Content
</div>
```
- Background: White
- Border Radius: 0.5rem
- Shadow: Subtle
- Hover Shadow: Enhanced

### Spacing System

```
0:    0px
1:    0.25rem (4px)
2:    0.5rem  (8px)
3:    0.75rem (12px)
4:    1rem    (16px)
6:    1.5rem  (24px)
8:    2rem    (32px)
12:   3rem    (48px)
16:   4rem    (64px)
20:   5rem    (80px)
24:   6rem    (96px)
```

## Layout Patterns

### Section Padding
```css
.section-padding {
  padding: 3rem 1rem;  /* Mobile */
}

@media (md) {
  .section-padding {
    padding: 5rem 2rem;
  }
}

@media (lg) {
  .section-padding {
    padding: 6rem 3rem;
  }
}
```

### Container
```css
max-width: 80rem;  /* 1280px */
```

### Grid Layouts
- Mobile: 1 column
- Tablet: 2 columns
- Desktop: 3-4 columns
- Gap: 2rem (32px)

## Animation Guidelines

### Timing
- Quick interactions: 200ms
- Hover effects: 300ms
- Page transitions: 400-600ms
- Scroll animations: 600-800ms

### Easing
- UI elements: `ease-out`
- Entrances: `ease-out`
- Exits: `ease-in`
- Continuous: `ease-in-out`

### Recommendations
- Use `will-change` for smooth animations
- Prefer transforms and opacity for performance
- Mobile: Reduce motion for accessibility
- Max animation duration: 1-2 seconds

## Responsive Breakpoints

```
sm:  640px
md:  768px
lg:  1024px
xl:  1280px
2xl: 1536px
```

## Accessibility

- Color contrast: WCAG AA compliant
- Focus states: Visible outline
- Keyboard navigation: Fully supported
- Semantic HTML: Proper structure
- Alt text: Required for images

## Icons

Using emoji for simplicity:
- Action: 🚀
- Technology: 💻, 📱, ☁️, 🤖
- Design: 🎨
- People: 👥, 👨‍💼, 👩‍💻
- Media: 📊, 📈, 📸

## Best Practices

1. **Consistency**: Use established components
2. **Spacing**: Follow the spacing system
3. **Color**: Maintain color hierarchy
4. **Typography**: Use defined font sizes
5. **Animations**: Keep it subtle and purposeful
6. **Performance**: Optimize assets
7. **Accessibility**: Consider all users
8. **Mobile First**: Design for mobile, enhance for desktop
