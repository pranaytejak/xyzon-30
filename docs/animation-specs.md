# Animation Specifications

## Animation Principles

1. **Purpose**: Every animation should enhance user experience
2. **Performance**: Use GPU-accelerated properties (transform, opacity)
3. **Duration**: Keep animations between 200ms - 800ms
4. **Feedback**: Provide visual feedback for all interactions
5. **Accessibility**: Respect `prefers-reduced-motion`

## Animation Types

### 1. Entrance Animations

#### Fade In
```tsx
const fadeInVariants = {
  hidden: { opacity: 0 },
  visible: { opacity: 1, transition: { duration: 0.6 } },
}
```
- Use for: Subtle entrances, text reveals
- Duration: 400-600ms

#### Slide Up
```tsx
const slideUpVariants = {
  hidden: { opacity: 0, y: 30 },
  visible: {
    opacity: 1,
    y: 0,
    transition: { duration: 0.6, ease: 'easeOut' },
  },
}
```
- Use for: Cards entering from bottom
- Duration: 600ms
- Distance: 30px

#### Slide Down
```tsx
const slideDownVariants = {
  hidden: { opacity: 0, y: -30 },
  visible: {
    opacity: 1,
    y: 0,
    transition: { duration: 0.6, ease: 'easeOut' },
  },
}
```
- Use for: Headers, navigation
- Duration: 600ms
- Distance: 30px

#### Slide Left/Right
```tsx
const slideLeftVariants = {
  hidden: { opacity: 0, x: 30 },
  visible: {
    opacity: 1,
    x: 0,
    transition: { duration: 0.6, ease: 'easeOut' },
  },
}
```
- Use for: Content alternating layout
- Duration: 600ms
- Distance: 30px

#### Scale In
```tsx
const scaleInVariants = {
  hidden: { opacity: 0, scale: 0.9 },
  visible: {
    opacity: 1,
    scale: 1,
    transition: { duration: 0.5, ease: 'easeOut' },
  },
}
```
- Use for: Modals, important elements
- Duration: 500ms
- Scale: 90% → 100%

### 2. Scroll Animations

#### Scroll Trigger
```tsx
const [ref, isInView] = useScrollTrigger(threshold = 0.3)
```
- Trigger when 30% of element is visible
- Animation starts on first scroll into view
- Non-repeating

#### Parallax Effect
```tsx
animate={{ y: [0, 20, 0] }}
transition={{ duration: 8, repeat: Infinity }}
```
- Speed ratio: 0.3 - 0.7
- Creates depth perception
- Useful for backgrounds

### 3. Hover Animations

#### Lift Effect
```tsx
whileHover={{ y: -10 }}
className="card-base"
```
- Translate Y: -10px
- Add shadow on hover
- Smooth transition: 300ms

#### Scale Effect
```tsx
whileHover={{ scale: 1.05 }}
```
- Scale: 105%
- Subtle growth
- Use for interactive elements

#### Color Shift
```tsx
hover:text-primary-600
transition-colors duration-300
```
- Smooth color transition
- Duration: 300ms

### 4. Tap/Active Animations

#### Press Effect
```tsx
whileTap={{ scale: 0.95 }}
```
- Scale: 95%
- Immediate feedback
- Creates tactile feeling

#### Ripple Effect
```tsx
animate={{ scale: [1, 1.5], opacity: [1, 0] }}
```
- Used for button clicks
- Duration: 600ms
- Radiates outward

### 5. Stagger Animations

#### Stagger Container
```tsx
const containerVariants = {
  hidden: { opacity: 0 },
  visible: {
    opacity: 1,
    transition: {
      staggerChildren: 0.12,
      delayChildren: 0.3,
    },
  },
}
```
- Delay between children: 120ms
- Initial delay: 300ms
- Use for lists, grids

#### Stagger Item
```tsx
const itemVariants = {
  hidden: { opacity: 0, y: 20 },
  visible: { opacity: 1, y: 0 },
}
```
- Each item inherits parent's timing
- Combined with container

### 6. Micro-interactions

#### Button Hover
```tsx
className="hover:shadow-lg transition-shadow duration-300"
```
- Shadow enhancement
- Smooth transition
- Duration: 300ms

#### Loading State
```tsx
animate={{ rotate: 360 }}
transition={{ duration: 1, repeat: Infinity, ease: 'linear' }}
```
- Continuous rotation
- Duration: 1 second
- Linear easing

#### Success Animation
```tsx
animate={{ scale: [0, 1.1, 1] }}
transition={{ duration: 0.5 }}
```
- Pop effect
- Celebratory feel

### 7. Page Transitions

#### Route Change
```tsx
initial={{ opacity: 0, y: 20 }}
animate={{ opacity: 1, y: 0 }}
transition={{ duration: 0.4 }}
```
- Duration: 400-600ms
- Opacity + Y translation
- Smooth flow between pages

#### Modal Entry
```tsx
initial={{ opacity: 0, scale: 0.9 }}
animate={{ opacity: 1, scale: 1 }}
exit={{ opacity: 0, scale: 0.9 }}
transition={{ duration: 0.3 }}
```
- Scale + Fade
- Duration: 300ms

## Performance Optimization

### Use GPU-Accelerated Properties
✅ Good:
- `transform: translateX(), translateY(), scale(), rotate()`
- `opacity`

❌ Avoid:
- `left`, `top`, `width`, `height`
- `backgroundColor`
- `box-shadow` (can be acceptable)

### Easing Functions
```
easeOut   - Starts fast, ends slow (entrances)
easeIn    - Starts slow, ends fast (exits)
easeInOut - Both (continuous)
linear    - Constant speed (rotations)
```

### Reduced Motion
```css
@media (prefers-reduced-motion: reduce) {
  * {
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
  }
}
```

## Implementation Examples

### Card Animation
```tsx
<motion.div
  initial={{ opacity: 0, y: 20 }}
  whileInView={{ opacity: 1, y: 0 }}
  whileHover={{ y: -10, boxShadow: '0 20px 40px rgba(0,0,0,0.1)' }}
  transition={{ duration: 0.6, ease: 'easeOut' }}
  viewport={{ once: true, amount: 0.3 }}
  className="card-base"
>
  Content
</motion.div>
```

### Text Stagger
```tsx
<motion.div
  variants={containerVariants}
  initial="hidden"
  whileInView="visible"
  viewport={{ once: true }}
>
  {words.map((word) => (
    <motion.span key={word} variants={itemVariants}>
      {word}
    </motion.span>
  ))}
</motion.div>
```

### Parallax Background
```tsx
<motion.div
  animate={{ y: [0, 20, 0] }}
  transition={{ duration: 8, repeat: Infinity }}
  className="bg-gradient-to-br from-primary-200 to-primary-400"
/>
```

## Testing Animations

- Test on low-end devices
- Test with reduced motion
- Measure performance in DevTools
- Check CSS animations on 60fps
- Validate accessibility

## Common Mistakes to Avoid

1. ❌ Animations too slow (> 2 seconds)
2. ❌ Too many simultaneous animations
3. ❌ Animating non-GPU properties
4. ❌ Missing accessibility considerations
5. ❌ Inconsistent animation timing
6. ❌ Animations that distract from content
7. ❌ Not testing on real devices
8. ❌ Forgetting about mobile performance
