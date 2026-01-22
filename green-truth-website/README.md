# Green Truth Collective - Static Website Package

## Website Overview
A redesigned activist-style website for cybersecurity training simulation purposes. Features bold typography, dark theme with green accents, and responsive mobile-first design.

## Folder Structure
```
green-truth-website/
├── index.html          # Homepage
├── exposures.html      # Exposed Companies page
├── manifesto.html      # Manifesto page
├── take-action.html    # Take Action page
├── contact.html        # Contact page
├── css/
│   └── styles.css      # Main stylesheet
├── assets/
│   └── green-truth-logo.png
└── README.md           # This file
```

## Apache Deployment Instructions

### Step 1: Upload Files
Upload the entire `green-truth-website` folder contents to your Apache web server's document root:

- **Default locations:**
  - Ubuntu/Debian: `/var/www/html/`
  - CentOS/RHEL: `/var/www/html/`
  - Windows (XAMPP): `C:\xampp\htdocs\`

```bash
# Example using SCP (Linux/Mac):
scp -r ./green-truth-website/* user@yourserver:/var/www/html/

# Or using rsync:
rsync -avz ./green-truth-website/* user@yourserver:/var/www/html/
```

### Step 2: Set File Permissions
Ensure proper file permissions:

```bash
# Set directory permissions
sudo chown -R www-data:www-data /var/www/html
sudo chmod -R 755 /var/www/html
```

### Step 3: Verify Apache Configuration
Ensure Apache is properly configured:

```bash
# Check Apache status
sudo systemctl status apache2  # Ubuntu/Debian
sudo systemctl status httpd    # CentOS/RHEL

# Restart Apache if needed
sudo systemctl restart apache2
```

### Step 4: Test the Website
Open your browser and navigate to:
- `http://your-server-ip/` or
- `http://your-domain.com/`

## Browser Compatibility
Tested and compatible with:
- ✓ Google Chrome (latest)
- ✓ Mozilla Firefox (latest)
- ✓ Safari (latest)
- ✓ Microsoft Edge (latest)

## Responsive Design
Mobile-first design with breakpoints:
- Mobile: 320px - 480px
- Tablet: 481px - 768px
- Desktop: 769px - 1024px
- Large Desktop: 1025px+

## Typography
The website uses Google Fonts loaded via CSS:
- **Headlines:** Bebas Neue (bold, activist-style)
- **Body Text:** Inter (clean, modern)

**Note:** Requires internet connection for Google Fonts. For offline use, download fonts and update the CSS import paths.

## Color Palette (from Logo)
- Primary Green: `#4CAF50`
- Dark Green: `#1B5E20`
- Forest Green: `#2E7D32`
- Background: `#0D0D0D`
- Accent Red: `#E53935`

## Training Simulation Notice
⚠️ **IMPORTANT:** This website is fictional content created for cybersecurity awareness training purposes only. All companies, events, and claims mentioned are entirely fictional.

---
*Package created for cybersecurity training simulation*
