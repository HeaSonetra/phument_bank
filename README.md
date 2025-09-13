# Tech Bank - Digital Banking Website

A modern, responsive website for Tech Bank with comprehensive privacy policy and easy deployment options.

## Features

- 🏦 Modern banking website design
- 📱 Fully responsive (mobile-first)
- 🔒 Comprehensive privacy policy
- 🎨 Blue and red theme colors
- ⚡ Fast loading and optimized
- 🔧 Easy deployment to multiple platforms

## Pages

- **Home** (`index.html`) - Main landing page with services and information
- **Privacy Policy** (`privacy-policy.html`) - Comprehensive privacy policy page

## Deployment Options

### Firebase Hosting
1. Install Firebase CLI: `npm install -g firebase-tools`
2. Login: `firebase login`
3. Initialize: `firebase init hosting`
4. Deploy: `firebase deploy`

### Netlify
1. Connect your GitHub repository to Netlify
2. Netlify will automatically deploy using the `netlify.toml` configuration
3. Or drag and drop the project folder to Netlify dashboard

### GitHub Pages
1. Push code to GitHub repository
2. Go to repository Settings > Pages
3. Select source as "GitHub Actions"
4. The workflow will automatically deploy on push to main branch

## File Structure

```
├── index.html              # Main homepage
├── privacy-policy.html     # Privacy policy page
├── styles.css             # All CSS styles
├── script.js              # JavaScript functionality
├── firebase.json          # Firebase hosting config
├── netlify.toml           # Netlify deployment config
├── .github/workflows/     # GitHub Actions workflow
└── README.md              # This file
```

## Privacy Policy

The website includes a comprehensive privacy policy that covers:
- Data collection practices
- Information usage
- Data security measures
- User rights
- Compliance with regulations (GDPR, CCPA, etc.)
- Clear statement: "We do not collect or share personal data beyond what is necessary"

## Technologies Used

- HTML5
- CSS3 (with Flexbox and Grid)
- Vanilla JavaScript
- Font Awesome icons
- Responsive design principles

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers

## Customization

To customize the website:
1. Edit `styles.css` for styling changes
2. Modify `index.html` for content changes
3. Update `script.js` for functionality changes
4. Customize `privacy-policy.html` for privacy policy updates

## License

© 2024 Tech Bank. All rights reserved.
