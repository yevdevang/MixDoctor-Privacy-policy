# MixDoctor Privacy Policy

Professional privacy policy page for the MixDoctor audio analysis application.

## 🌐 Live Preview

Open `index.html` in any web browser to view the privacy policy page.

## 📁 Files

- `index.html` - Main privacy policy page with comprehensive content
- `styles.css` - Modern, responsive styling matching the app's purple theme
- `README.md` - This file

## 🎨 Design Features

- **Modern UI**: Clean, professional design with purple gradient theme matching the app
- **Fully Responsive**: Optimized for desktop, tablet, and mobile devices
- **Easy Navigation**: Sticky header with anchor links to all sections
- **Accessible**: Semantic HTML with proper heading hierarchy
- **Print-Friendly**: Optimized styles for printing

## 🚀 Deployment Options

### Option 1: GitHub Pages (Free)
1. Push this folder to a GitHub repository
2. Go to Settings > Pages
3. Select main branch and save
4. Your page will be live at `https://yourusername.github.io/repository-name`

### Option 2: Netlify (Free)
1. Go to [netlify.com](https://netlify.com)
2. Drag and drop this folder
3. Your site will be live instantly with a custom URL

### Option 3: Vercel (Free)
1. Install Vercel CLI: `npm i -g vercel`
2. Run `vercel` in this directory
3. Follow the prompts

### Option 4: Any Web Host
Simply upload `index.html` and `styles.css` to your web hosting via FTP/SFTP.

## ✏️ Customization

### Update Contact Information
In `index.html`, find the contact section and update:
- Email addresses (currently set to `privacy@mixdoctor.app` and `support@mixdoctor.app`)

### Change Colors
In `styles.css`, modify the CSS variables at the top:
```css
:root {
    --primary-color: #7C3AED;  /* Main purple */
    --primary-dark: #6D28D9;   /* Darker purple */
    --primary-light: #A78BFA;  /* Lighter purple */
    --accent-color: #EC4899;   /* Pink accent */
}
```

### Update Last Updated Date
Change the date in the hero section of `index.html`:
```html
<p class="subtitle">Last Updated: December 26, 2025</p>
```

## 📄 Content Included

The privacy policy covers:
- ✅ Overview of privacy practices
- ✅ Information collection details
- ✅ Data usage and processing
- ✅ Security measures
- ✅ Third-party services (Claude AI, iCloud, App Store)
- ✅ User rights and data control
- ✅ Children's privacy (COPPA compliance)
- ✅ GDPR compliance (EU users)
- ✅ CCPA compliance (California users)
- ✅ Contact information
- ✅ Policy change notification process

## 🔗 Linking from Your App

Add this URL to your app's settings or about page. Example code for iOS:

```swift
import SwiftUI

struct PrivacyPolicyView: View {
    var body: some View {
        Link("Privacy Policy", 
             destination: URL(string: "https://yourdomain.com/privacy")!)
    }
}
```

Or use a WebView to display it in-app:

```swift
import SwiftUI
import WebKit

struct PrivacyPolicyWebView: View {
    var body: some View {
        WebView(url: URL(string: "https://yourdomain.com/privacy")!)
            .navigationTitle("Privacy Policy")
    }
}
```

## 📱 App Store Requirements

This privacy policy satisfies App Store requirements for:
- Data collection disclosure
- Third-party service usage
- User data rights
- Regional compliance (GDPR, CCPA)
- Children's privacy (COPPA)

## 🛠️ Technical Details

- **Framework**: Pure HTML5 + CSS3 (no JavaScript required)
- **Browser Support**: All modern browsers (Chrome, Firefox, Safari, Edge)
- **Mobile Friendly**: Responsive design with mobile-first approach
- **Performance**: Lightweight, fast loading
- **SEO Optimized**: Proper meta tags and semantic HTML

## 📝 License

This privacy policy template is provided as-is for the MixDoctor application. 
Customize as needed for your specific requirements and legal jurisdiction.

## ⚠️ Legal Disclaimer

While this privacy policy template covers common requirements, it's recommended to:
1. Have it reviewed by a legal professional
2. Customize it for your specific data practices
3. Update it regularly as your app evolves
4. Consult with a lawyer for specific legal compliance in your jurisdiction

---

Made with ❤️ for MixDoctor
