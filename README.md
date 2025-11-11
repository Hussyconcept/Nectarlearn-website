# NectarLearn Tutors Website

A modern, responsive website for NectarLearn Tutors - connecting students, tutors, and schools in Lagos, Nigeria.

## Features

- **Responsive Design** - Works seamlessly on desktop, tablet, and mobile devices
- **Modern UI** - Clean, professional design inspired by contemporary education platforms
- **Smooth Animations** - Engaging scroll animations and hover effects
- **Easy Navigation** - Sticky navigation bar with smooth scrolling
- **Call-to-Action Buttons** - Multiple CTAs for different user types (students, tutors, schools)

## Pages/Sections

1. **Home** - Hero section with main value proposition
2. **About Us** - Mission, vision, and core values
3. **Join as Tutor** - Information and application for tutors
4. **Request Tutor** - How parents/schools can request tutors
5. **Student Mentorship** - Details about mentorship programs
6. **Partnership** - Information for schools and organizations
7. **Contact** - Contact information and social media links

## Setup Instructions

1. Download all files to a folder on your computer
2. Open `index.html` in a web browser
3. That's it! No build process or dependencies required

## Customization

### Adding Google Form Links

Open `script.js` and update the form URLs in the `buttons` object:

```javascript
const buttons = {
    'Request a Tutor': 'YOUR_GOOGLE_FORM_URL_HERE',
    'Join as a Tutor': 'YOUR_GOOGLE_FORM_URL_HERE',
    // ... etc
};
```

Then uncomment line 47 to enable redirects.

### Changing Colors

Open `styles.css` and modify the CSS variables at the top:

```css
:root {
    --primary-color: #4A90E2;  /* Main brand color */
    --secondary-color: #2C3E50; /* Dark text color */
    --accent-color: #FFA500;    /* Accent color */
}
```

### Adding Images

Replace the gradient placeholders with actual images:

1. Add your images to an `images` folder
2. In `styles.css`, find `.hero-img-placeholder`, `.tutor-img`, etc.
3. Replace the gradient with: `background: url('images/your-image.jpg');`
4. Add `background-size: cover; background-position: center;`

### Adding Phone Number

In `index.html`, find `+234 [Your Business Line]` and replace with your actual number.

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## Technologies Used

- HTML5
- CSS3 (with CSS Grid and Flexbox)
- Vanilla JavaScript
- Google Fonts (Inter)

## Contact

For questions about this website, contact NectarLearn Tutors:
- Email: NectarLearnsolutions@gmail.com
- Location: Lagos, Nigeria
