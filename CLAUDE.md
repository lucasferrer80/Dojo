# Divorce and Conquer - Law Firm Website

## Project Overview

Professional website for "Divorce and Conquer" - a family law firm specializing in divorce and custody litigation. The firm positions itself as "The Protector" with the tagline "We are your shield."

## Tech Stack

- **HTML5** - Semantic markup for accessibility and SEO
- **CSS3** - Custom properties, Flexbox, Grid, animations
- **Vanilla JavaScript** - No frameworks, pure JS for interactivity
- **Libraries allowed**:
  - AOS (Animate on Scroll) for scroll animations
  - Google Fonts for typography
  - Font Awesome for icons

## Design System

### Color Palette

```css
:root {
  /* Primary Colors */
  --color-primary: #006D77;      /* Deep Teal - main brand color */
  --color-secondary: #2C3E50;    /* Charcoal - text and accents */
  --color-accent: #EDF6F9;       /* Soft White - backgrounds */

  /* Supporting Colors */
  --color-sage: #83C5BE;         /* Sage Green - highlights */
  --color-cream: #FDFBF7;        /* Cream - alternate backgrounds */
  --color-gold: #C9A227;         /* Gold - CTAs and accents */

  /* Neutral Colors */
  --color-white: #FFFFFF;
  --color-dark: #1A1A1A;
  --color-gray-light: #F5F5F5;
  --color-gray: #6B7280;
}
```

### Typography

```css
/* Google Fonts Import */
@import url('https://fonts.googleapis.com/css2?family=Merriweather:wght@400;700;900&family=Open+Sans:wght@300;400;500;600;700&display=swap');

:root {
  /* Font Families */
  --font-heading: 'Merriweather', Georgia, serif;
  --font-body: 'Open Sans', Arial, sans-serif;

  /* Font Sizes - Mobile First */
  --text-xs: 0.75rem;    /* 12px */
  --text-sm: 0.875rem;   /* 14px */
  --text-base: 1rem;     /* 16px */
  --text-lg: 1.125rem;   /* 18px */
  --text-xl: 1.25rem;    /* 20px */
  --text-2xl: 1.5rem;    /* 24px */
  --text-3xl: 1.875rem;  /* 30px */
  --text-4xl: 2.25rem;   /* 36px */
  --text-5xl: 3rem;      /* 48px */
  --text-6xl: 3.75rem;   /* 60px */

  /* Line Heights */
  --leading-tight: 1.25;
  --leading-normal: 1.5;
  --leading-relaxed: 1.625;
}
```

### Spacing Scale

```css
:root {
  --space-1: 0.25rem;   /* 4px */
  --space-2: 0.5rem;    /* 8px */
  --space-3: 0.75rem;   /* 12px */
  --space-4: 1rem;      /* 16px */
  --space-5: 1.25rem;   /* 20px */
  --space-6: 1.5rem;    /* 24px */
  --space-8: 2rem;      /* 32px */
  --space-10: 2.5rem;   /* 40px */
  --space-12: 3rem;     /* 48px */
  --space-16: 4rem;     /* 64px */
  --space-20: 5rem;     /* 80px */
  --space-24: 6rem;     /* 96px */
}
```

## File Structure

```
/
├── index.html              # Homepage
├── about.html              # About Us page
├── calculator.html         # Alimony Calculator page
├── contact.html            # Contact page
├── css/
│   ├── styles.css          # Main stylesheet
│   ├── components.css      # Reusable components
│   └── responsive.css      # Media queries
├── js/
│   ├── main.js             # Main JavaScript file
│   ├── calculator.js       # Calculator logic
│   ├── validation.js       # Form validation
│   └── navigation.js       # Mobile nav & scroll effects
├── images/
│   ├── logo.svg            # Company logo
│   ├── hero/               # Hero images
│   ├── team/               # Team photos
│   ├── gallery/            # Office/case gallery
│   └── icons/              # Custom icons
└── CLAUDE.md               # This file
```

## Page Specifications

### 1. Homepage (index.html)

#### Hero Section
- Full-viewport height hero with overlay gradient
- Background: Professional image (courtroom, handshake, or scales of justice)
- Large headline: "Divorce and Conquer" with tagline "We Are Your Shield"
- Subheadline: "Protecting Your Rights, Securing Your Future"
- Two CTA buttons: "Free Consultation" (primary) and "Learn More" (secondary)
- Subtle scroll indicator animation

#### Services Section
- Section title: "How We Protect You"
- 4-6 service cards in a responsive grid:
  - Divorce & Separation
  - Child Custody & Support
  - Alimony & Spousal Support
  - Property Division
  - Mediation Services
  - Prenuptial Agreements
- Each card: icon, title, brief description, "Learn More" link
- Hover effects with subtle animations

#### About Preview Section
- Two-column layout (image + text)
- Headline: "Fighting For Families Since 2005"
- Brief firm history and mission
- Key statistics: Years of experience, Cases won, Clients served
- CTA button: "Meet Our Team"

#### SEO Content Section
- Rich text content for Google ranking
- Topics to cover:
  - "Understanding Your Rights in [State] Divorce"
  - "What to Expect During Divorce Proceedings"
  - "How Custody Decisions Are Made"
- Internal links to other pages
- Structured with H2, H3 headings for SEO

#### Calculator CTA Section
- Eye-catching banner with gradient background
- Headline: "Estimate Your Alimony"
- Brief description of the calculator tool
- Large CTA button: "Try Our Free Calculator"
- Small disclaimer text about estimates

#### Why Choose Us Section
- Section title: "Why Families Trust Us"
- 4-6 feature boxes:
  - 20+ Years Experience
  - 95% Success Rate
  - Compassionate Approach
  - 24/7 Availability
  - Free Initial Consultation
  - Flexible Payment Plans
- Each with icon, number/stat, and description

#### Gallery Section
- Section title: "Our Offices & Team"
- Masonry or grid layout
- 6-8 professional images
- Lightbox functionality on click
- Hover overlay with image title

#### Reviews/Testimonials Section
- Section title: "What Our Clients Say"
- Carousel/slider with client testimonials
- Each review: quote, client name (first name + last initial), star rating
- Auto-play with manual navigation dots
- Minimum 5 testimonials

#### Footer
- Multi-column layout:
  - Column 1: Logo, tagline, brief description
  - Column 2: Quick Links (pages)
  - Column 3: Services
  - Column 4: Contact Info (address, phone, email)
- Social media icons
- Newsletter signup form
- Copyright notice
- Privacy Policy & Terms links

### 2. About Us Page (about.html)

#### Hero Section
- Shorter hero (50vh)
- Background image of team or office
- Title: "About Divorce and Conquer"
- Breadcrumb navigation

#### Firm Story Section
- Headline: "Our Story"
- Founding story narrative
- Mission and values
- Timeline of key milestones (optional)

#### Experience Section
- Statistics display:
  - Years in Practice
  - Cases Handled
  - Success Rate
  - Team Members
- Animated counters on scroll

#### Team Section
- Grid of team member cards
- Each card: photo, name, title, brief bio
- Click to expand full bio (modal or accordion)
- Minimum 4 team members

#### Locations Section
- Section title: "Our Offices"
- Map integration (static image or embedded)
- Office cards with:
  - Address
  - Phone
  - Hours
  - "Get Directions" link
- Support for multiple locations

#### Values Section
- "Our Core Values" with icon-driven cards:
  - Integrity
  - Compassion
  - Excellence
  - Confidentiality

#### CTA Section
- "Ready to Talk?" banner
- Phone number prominently displayed
- "Schedule Consultation" button

### 3. Contact Page (contact.html)

#### Hero Section
- Compact hero (40vh)
- Title: "Contact Us"
- Subtitle: "We're here to help"

#### Contact Form Section
- Two-column layout: form + contact info

##### Form Fields (with validation):
```
Name (required)
- Min 2 characters
- Letters and spaces only
- Error: "Please enter a valid name"

Email (required)
- Valid email format
- Error: "Please enter a valid email address"

Phone (required)
- US phone format (XXX) XXX-XXXX
- Auto-format as user types
- Error: "Please enter a valid phone number"

Message (required)
- Min 10 characters
- Max 1000 characters
- Character counter
- Error: "Please enter at least 10 characters"

Preferred Contact Method (optional)
- Radio buttons: Phone, Email, Either

Best Time to Call (optional)
- Dropdown: Morning, Afternoon, Evening

Privacy checkbox (required)
- "I agree to the Privacy Policy"
```

##### Form Features:
- Real-time validation
- Clear error messages below each field
- Success message after submission
- Loading state during submission
- Form data stored in localStorage (draft save)

#### Contact Information Column
- Phone number (clickable on mobile)
- Email address (mailto link)
- Office address
- Business hours
- Emergency contact note

#### Map Section
- Full-width map embed
- Office location marker
- Address overlay card

### 4. Alimony Calculator Page (calculator.html)

#### Hero Section
- Compact hero
- Title: "Alimony & Support Calculator"
- Disclaimer: "Estimates for informational purposes only"

#### Calculator Section

##### Input Fields:
```
Email Address (required)
- Valid email format
- Placeholder: "your@email.com"
- Note: "Results will be sent to your email"

Years Married (required)
- Number input, min 0, max 50
- Slider alternative option
- Error: "Please enter years married (0-50)"

Your Annual Income - Spouse A (required)
- Currency format with commas
- Min $0, Max $10,000,000
- Placeholder: "$75,000"
- Error: "Please enter a valid income"

Spouse's Annual Income - Spouse B (required)
- Same format as Spouse A

State (required)
- Dropdown with all US states
- Affects calculation formula

Number of Children (optional)
- Number input, min 0, max 10
- Affects child support calculation

Custody Arrangement (optional)
- Dropdown: Full, Joint, Shared, N/A
```

##### Calculator Logic:
```javascript
// Basic Alimony Formula (simplified)
function calculateAlimony(yearsMarried, incomeA, incomeB, state) {
  const higherIncome = Math.max(incomeA, incomeB);
  const lowerIncome = Math.min(incomeA, incomeB);
  const incomeDifference = higherIncome - lowerIncome;

  // Duration factor (longer marriages = longer support)
  let durationFactor = Math.min(yearsMarried / 20, 1);

  // Base calculation (30-35% of income difference)
  let monthlyAlimony = (incomeDifference * 0.30 * durationFactor) / 12;

  // State adjustments (simplified multipliers)
  const stateMultipliers = {
    'CA': 1.1, 'NY': 1.15, 'TX': 0.9, 'FL': 0.95,
    // Add more states...
    'default': 1.0
  };

  monthlyAlimony *= stateMultipliers[state] || stateMultipliers['default'];

  return Math.round(monthlyAlimony);
}

// Child Support Formula (simplified)
function calculateChildSupport(incomeA, incomeB, numChildren, custody) {
  const combinedIncome = incomeA + incomeB;
  const percentages = {
    1: 0.17, 2: 0.25, 3: 0.29, 4: 0.31, 5: 0.35
  };

  const baseSupport = combinedIncome * (percentages[numChildren] || 0.35);
  const higherEarnerShare = Math.max(incomeA, incomeB) / combinedIncome;

  return Math.round((baseSupport * higherEarnerShare) / 12);
}
```

##### Results Display:
- Animated reveal of results
- Monthly alimony estimate
- Duration estimate (if applicable)
- Child support estimate (if children entered)
- Total monthly support
- Visual chart/graph showing breakdown
- Clear CTA: "Discuss Your Case With Us"

##### Disclaimer Section:
- Important notice about estimates
- Factors that affect actual amounts
- Encouragement to consult an attorney

#### FAQ Section
- Accordion-style FAQs about alimony
- Topics:
  - How is alimony calculated?
  - How long do I pay/receive alimony?
  - Can alimony be modified?
  - What about child support?

## Responsive Breakpoints

```css
/* Mobile First Approach */

/* Small phones */
@media (max-width: 320px) { }

/* Standard phones */
@media (min-width: 480px) { }

/* Large phones / Small tablets */
@media (min-width: 640px) { }

/* Tablets */
@media (min-width: 768px) { }

/* Small laptops */
@media (min-width: 1024px) { }

/* Desktops */
@media (min-width: 1280px) { }

/* Large screens */
@media (min-width: 1536px) { }
```

## Performance Requirements

1. **Page Load Speed**
   - Target: < 3 seconds on 3G
   - Minimize HTTP requests
   - Use CSS sprites for icons where possible

2. **Images**
   - Use WebP format with JPEG fallback
   - Implement lazy loading
   - Provide multiple sizes with srcset
   - Compress all images (< 200KB for large images)

3. **CSS**
   - Minimize unused CSS
   - Use CSS custom properties
   - Critical CSS inlined in `<head>`

4. **JavaScript**
   - Defer non-critical scripts
   - Use async where possible
   - Minimize DOM manipulation

5. **Fonts**
   - Use `font-display: swap`
   - Preload critical fonts
   - Limit font weights loaded

## Accessibility Requirements

- WCAG 2.1 AA compliance
- Semantic HTML elements
- ARIA labels where needed
- Keyboard navigation support
- Focus visible states
- Color contrast ratio minimum 4.5:1
- Alt text for all images
- Form labels and error messages
- Skip to content link

## SEO Requirements

- Semantic HTML5 structure
- Meta descriptions for each page
- Open Graph tags
- Schema.org structured data (LocalBusiness, Attorney)
- XML sitemap
- Robots.txt
- Canonical URLs
- Mobile-friendly design
- Fast load times

## Browser Support

- Chrome (last 2 versions)
- Firefox (last 2 versions)
- Safari (last 2 versions)
- Edge (last 2 versions)
- iOS Safari
- Chrome for Android

## Content Guidelines

### Tone of Voice
- Professional but approachable
- Empathetic and understanding
- Confident without being aggressive
- Clear and jargon-free
- Reassuring and supportive

### Key Messages
- "We are your shield"
- "Protecting your rights, securing your future"
- "Fighting for families"
- "Compassionate, experienced, relentless"

### Legal Disclaimers
- Calculator results are estimates only
- Past results don't guarantee future outcomes
- Consultation does not create attorney-client relationship
- Privacy policy compliance

## Form Validation Rules

### JavaScript Validation Functions

```javascript
// validation.js

const validators = {
  required: (value) => value.trim() !== '',

  email: (value) => /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(value),

  phone: (value) => /^\(?([0-9]{3})\)?[-. ]?([0-9]{3})[-. ]?([0-9]{4})$/.test(value),

  name: (value) => /^[a-zA-Z\s'-]{2,50}$/.test(value),

  minLength: (value, min) => value.length >= min,

  maxLength: (value, max) => value.length <= max,

  number: (value, min, max) => {
    const num = parseFloat(value);
    return !isNaN(num) && num >= min && num <= max;
  },

  currency: (value) => /^\$?[\d,]+(\.\d{2})?$/.test(value)
};

// Phone auto-format
function formatPhone(input) {
  let value = input.replace(/\D/g, '');
  if (value.length >= 6) {
    value = `(${value.slice(0,3)}) ${value.slice(3,6)}-${value.slice(6,10)}`;
  } else if (value.length >= 3) {
    value = `(${value.slice(0,3)}) ${value.slice(3)}`;
  }
  return value;
}

// Currency auto-format
function formatCurrency(input) {
  let value = input.replace(/\D/g, '');
  return '$' + Number(value).toLocaleString();
}
```

## Animation Guidelines

- Use CSS transitions for hover states (200-300ms)
- Use AOS library for scroll animations
- Keep animations subtle and professional
- Respect `prefers-reduced-motion` media query
- Avoid animations that block content visibility

## Implementation Checklist

### Phase 1: Setup
- [ ] Create file structure
- [ ] Set up CSS custom properties
- [ ] Import fonts and icons
- [ ] Create base styles

### Phase 2: Components
- [ ] Header/Navigation
- [ ] Footer
- [ ] Buttons
- [ ] Cards
- [ ] Forms
- [ ] Hero sections

### Phase 3: Pages
- [ ] Homepage
- [ ] About Us
- [ ] Contact
- [ ] Calculator

### Phase 4: Functionality
- [ ] Mobile navigation
- [ ] Form validation
- [ ] Calculator logic
- [ ] Scroll animations
- [ ] Lightbox gallery

### Phase 5: Optimization
- [ ] Image optimization
- [ ] Performance testing
- [ ] Accessibility audit
- [ ] Cross-browser testing
- [ ] Mobile testing

### Phase 6: Launch
- [ ] Final review
- [ ] SEO check
- [ ] Analytics setup
- [ ] Launch
