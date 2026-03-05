# AI Interview Coach

## Current State
New project. No existing code.

## Requested Changes (Diff)

### Add
- Full multi-page SaaS website with 4 routes: `/`, `/signup`, `/signin`, `/dashboard`
- Sticky navbar with logo and auth CTAs
- Hero section with animated SVG illustration and floating score cards
- Features section (3 cards with hover animations)
- How It Works timeline section (4 steps)
- Stats section with count-up animation on scroll
- Testimonials section (3 student cards with star ratings)
- Free Tools section (4 tool cards)
- Download Report section (3 download options)
- Education Bot section with dashboard preview card
- About section
- Footer with links and social icons
- Sign Up page: Full Name, Email, Mobile with OTP (60-second countdown), Password, Confirm Password
- Sign In page: Email/Username, Password, Remember Me checkbox, redirect to dashboard on submit
- Dashboard page: Welcome message from localStorage, stats cards, recent interviews list, education bot widget, quick actions, sidebar navigation
- CSS keyframe animations: floating/bobbing, fade-in on scroll (IntersectionObserver), count-up on scroll
- Hover effects: card lift, button glow + scale

### Modify
- Nothing (new project)

### Remove
- Nothing (new project)

## Implementation Plan
1. Backend: user profile storage (name, email), interview session records (mock data), dashboard stats
2. Frontend routing: React Router with 4 routes
3. Landing page: all 11 sections with animations
4. Sign Up page: form with OTP countdown state, validation
5. Sign In page: form with localStorage persistence, redirect
6. Dashboard page: sidebar layout, stats cards, recent interviews, bot widget
7. Global CSS: keyframes for float, fade-in, count-up trigger via IntersectionObserver
8. Responsive: mobile-first Tailwind classes throughout
