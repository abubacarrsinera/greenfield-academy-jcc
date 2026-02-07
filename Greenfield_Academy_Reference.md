<style>
    h4 {
        margin-top: 1.75rem;
    }
</style>
<div style="display: flex; justify-content: space-between; align-items: baseline;">
    <img src="../logo.png"  height="25px">
    <h2 style="text-align: left; text-decoration: none; background: none; border-radius: 0; border: none; box-shadow: none; color: #4B5563; font-size: 18px; font-weight: 500; padding-left: 0; margin-top: 10px; text-transform: uppercase">JCC ITP101 Online - 2026 Pre Semester 1</h2>
</div>

<h2 style="text-align: center; margin-bottom: 30px;">Instructor Reference: Greenfield Academy (HTML + CSS)</h2>

This is a fully-styled sample website demonstrating HTML and CSS best practices for the final project.

---

## Project Overview

**Business:** Greenfield Academy - Private School  
**Pages:** 5 (Home, About, Programs, Gallery, Contact)  
**Styling:** Full CSS with Flexbox, Grid, and responsive design

---

## Folder Structure

```
greenfield-academy/
├── index.html
├── about.html
├── programs.html
├── gallery.html
├── contact.html
├── css/
│   └── styles.css
└── images/
    ├── school-hero.jpg
    ├── school-bg.jpg
    ├── school-building.jpg
    ├── students-learning.jpg
    ├── principal.jpg
    ├── school-entrance.jpg
    ├── classroom.jpg
    ├── computer-lab.jpg
    ├── science-lab.jpg
    ├── primary-class.jpg
    ├── group-work.jpg
    ├── science-experiment.jpg
    ├── library.jpg
    ├── football-team.jpg
    ├── sports-day.jpg
    ├── debate-club.jpg
    ├── drama-performance.jpg
    ├── graduation.jpg
    ├── prize-giving.jpg
    ├── parents-meeting.jpg
    └── cultural-day.jpg
```

---

## Color Palette (Academic/Professional)

| Color | Hex Code | Usage |
|-------|----------|-------|
| Navy Blue | `#1E3A5F` | Primary - header, headings, text emphasis |
| Navy Light | `#2A4A73` | Primary hover state |
| Forest Green | `#2D6A4F` | Secondary - buttons, accents |
| Forest Dark | `#245740` | Secondary hover state |
| Gold | `#D4A03C` | Accent - badges, highlights |
| Gold Light | `#E8C068` | Accent hover state |
| Light Blue | `#E8F1F8` | Background sections |
| White | `#FFFFFF` | Cards, content areas |
| Text Dark | `#333333` | Main body text |
| Text Light | `#666666` | Secondary text |
| Dark | `#1A1A1A` | Footer background |

---

## CSS Features Demonstrated

### CSS Variables
```css
:root {
    --color-primary: #1E3A5F;
    --color-secondary: #2D6A4F;
    --color-accent: #D4A03C;
    --spacing-md: 1.5rem;
    --border-radius: 8px;
}
```

### Flexbox (Navigation & Header)
```css
.header-content {
    display: flex;
    justify-content: space-between;
    align-items: center;
    flex-wrap: wrap;
}

nav ul {
    display: flex;
    flex-wrap: wrap;
    gap: var(--spacing-xs);
}
```

### CSS Grid (Cards & Gallery)
```css
.cards-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
    gap: var(--spacing-md);
}

.subjects-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
    gap: var(--spacing-sm);
}
```

### Responsive Design
```css
@media (max-width: 768px) {
    .header-content {
        flex-direction: column;
        text-align: center;
    }
    
    .about-content {
        grid-template-columns: 1fr;
    }
    
    .form-row {
        grid-template-columns: 1fr;
    }
}
```

---

## HTML Features Demonstrated

### Semantic Structure
- `<header>` with sticky navigation
- `<nav>` with proper ul > li > a structure
- `<main>` for primary content
- `<section>` for content grouping
- `<footer>` with multiple columns
- `<figure>` and `<figcaption>` for gallery images

### Forms (contact.html)
- Text inputs with labels
- Email and tel input types
- Date input type
- Select dropdowns with optgroups
- Textarea
- Submit and reset buttons
- Proper `for`/`id` pairing
- Two-column form layout using `.form-row`

### Lists
- Unordered lists (navigation, values, features)
- Activity lists with icons
- Opening hours list

### Links
- Internal navigation
- External links with `target="_blank"` (Google Maps)
- Button-styled links

---

## Page Breakdown

### index.html (Home)
- Hero section with gradient overlay + dual CTAs
- 3 feature cards (Education, Teachers, Facilities)
- Programs preview with grade badges
- Stats section (students, teachers, years, pass rate)
- Enrollment CTA

### about.html (About)
- Two-column story section
- Mission, Vision, Core Values
- Principal's message with circular photo
- Why Choose Us cards (6 features)

### programs.html (Programs)
- Primary School section with subjects grid
- Secondary School with three tracks (Science, Arts, Commercial)
- After-school activities list with icons
- Academic calendar with date badges
- Tuition fees information

### gallery.html (Gallery)
- 4 gallery sections (Campus, Learning, Sports, Events)
- 16 images total with hover captions
- Dark CTA section for campus tours

### contact.html (Contact)
- Comprehensive admission inquiry form
- Two-column form layout
- Select with optgroups (grade levels)
- Contact info sidebar with office hours
- 6-step admission process
- FAQ section

---

## Key CSS Classes

| Class | Purpose |
|-------|---------|
| `.container` | Max-width wrapper with auto margins |
| `.hero` | Full-width hero section with overlay |
| `.page-header` | Inner page header banner |
| `.bg-light` | Light blue background section |
| `.bg-white` | White background section |
| `.cards-grid` | Auto-fit grid for cards |
| `.card` | Styled card with shadow and hover |
| `.feature-card` | Card with top border accent |
| `.program-card` | Card with left border accent |
| `.grade-badge` | Pill-style grade level indicator |
| `.stats-section` | Dark background stats area |
| `.stat-item` | Individual stat with large number |
| `.values-list` | List with checkmark bullets |
| `.principal-message` | Two-column quote layout |
| `.program-detail` | Full-width program section |
| `.subjects-grid` | Grid for subject items |
| `.activity-item` | Activity with icon |
| `.calendar-item` | Calendar event with date badge |
| `.gallery-grid` | Image gallery grid |
| `.gallery-item` | Image with overlay caption |
| `.contact-grid` | Two-column form layout |
| `.contact-form` | Styled form container |
| `.contact-info` | Dark sidebar for contact details |
| `.form-row` | Two-column form fields |
| `.form-group` | Form field wrapper |
| `.hours-list` | Office hours with dotted borders |

---

## Gambian Context Elements

- Dalasi (D) currency for tuition fees (D8,000-D20,000 range)
- Brikama location (West Coast Region)
- Gambian phone format: +(220)
- WASSCE examinations reference
- Gambian academic terms (3 terms per year)
- Realistic school hours (8:00 AM - 3:00 PM)
- Local activities: Football, Cultural Day
- Gambian names: Awa Jallow (Principal)

---

## Unique Features in This Project

1. **Form with optgroups**: Grade selection uses grouped options
2. **Date input type**: For student date of birth
3. **Two-column form layout**: Using `.form-row` class
4. **Calendar component**: Events with date badges
5. **Subjects grid**: Subject items in grid layout
6. **Principal message**: Blockquote with photo
7. **Stats section**: Large numbers with accent color

---

## Notes for Students

This is an **instructor reference** demonstrating expected techniques. For the student project:

1. Students are NOT expected to match this exact complexity
2. Focus on correct HTML structure first
3. Add CSS progressively
4. The form can be simpler (fewer fields)
5. Placeholder images are fine - replace with real photos from Unsplash/Pexels
6. Tuition fees are realistic for Gambian private schools

---

## Image Sources Suggestions

For students getting images from Unsplash/Pexels:
- Search: "school building", "classroom", "students learning"
- Search: "computer lab", "science laboratory", "library"
- Search: "school sports", "graduation ceremony", "school event"
- Search: "african students", "primary school", "secondary school"

---

*By Omar Jasseh*  
*Course Instructor*

---

*JCC - Where Users Become Builders*
