# Mini Portfolio

A modern, responsive personal portfolio website featuring a sleek design, interactive navigation, project showcase, and contact form.

## Project Overview

This is a minimal yet elegant personal portfolio website built with vanilla HTML, CSS, and JavaScript. The site showcases a clean, modern design with smooth animations, responsive layout, and interactive elements. It includes a hero section, projects gallery, contact form with validation, and a fully functional mobile-responsive navigation menu.

## Features

- **Responsive Design**: Fully responsive layout that works seamlessly on desktop, tablet, and mobile devices
- **Sticky Navigation Bar**: Modern navigation bar with animated links (Home, Projects, Contact) that stays visible while scrolling
- **Hamburger Menu**: Mobile-friendly hamburger menu for easy navigation on smaller screens
- **Hero Section**: Eye-catching hero section with gradient background, floating animations, and call-to-action button
- **Projects Showcase**: Interactive project cards with hover effects, animations, and "View More" buttons
- **Contact Form**: Fully functional contact form with client-side validation for name, email, and message fields
- **Smooth Animations**: Smooth scrolling, fade-in animations, and interactive hover effects throughout
- **Modern Styling**: Gradient backgrounds, bold typography, and contemporary design elements
- **Form Validation**: Real-time validation with error messages and success alerts
- **Geometric Dividers**: Visual separators between sections for enhanced design appeal

## How to Run Locally

Follow these step-by-step instructions to run the portfolio locally on your machine:

### Option 1: Direct File Opening (Simplest)

1. **Clone or download the repository**
   ```bash
   git clone <your-repository-url>
   cd mini-portfolio
   ```

2. **Navigate to the project folder**
   - Open the `mini-portfolio` folder in your file explorer

3. **Open index.html**
   - Double-click on `index.html` to open it in your default web browser
   - The site should load immediately

### Option 2: Using a Local Web Server (Recommended)

For the best experience and to avoid any CORS issues, use a local web server:

1. **Open Terminal/Command Prompt**
   - Navigate to the project directory:
     ```bash
     cd path/to/mini-portfolio
     ```

2. **Start a local server**

   **Using Python 3:**
   ```bash
   python -m http.server 8000
   ```

   **Using Python 2:**
   ```bash
   python -m SimpleHTTPServer 8000
   ```

   **Using Node.js (if you have it installed):**
   ```bash
   npx serve
   ```
   or
   ```bash
   npx http-server
   ```

3. **Open in browser**
   - Open your web browser
   - Navigate to:
     - `http://localhost:8000` (for Python)
     - `http://localhost:3000` (for npx serve)
     - `http://localhost:8080` (for http-server)

4. **Stop the server**
   - Press `Ctrl + C` in the terminal to stop the server when you're done

## How to Publish Using GitHub Pages

Follow these steps to deploy your portfolio to GitHub Pages and make it accessible online:

### Step 1: Create a GitHub Repository

1. **Log in to GitHub**
   - Go to [github.com](https://github.com) and sign in to your account

2. **Create a new repository**
   - Click the "+" icon in the top right corner
   - Select "New repository"
   - Name your repository (e.g., `mini-portfolio` or `my-portfolio`)
   - Choose **Public** (required for free GitHub Pages)
   - **Do NOT** initialize with README, .gitignore, or license (since you already have files)
   - Click "Create repository"

### Step 2: Initialize Git and Push Files

1. **Open Terminal/Command Prompt**
   - Navigate to your project folder:
     ```bash
     cd path/to/mini-portfolio
     ```

2. **Initialize Git (if not already done)**
   ```bash
   git init
   ```

3. **Add all files**
   ```bash
   git add .
   ```

4. **Commit the files**
   ```bash
   git commit -m "Initial commit: Add portfolio website"
   ```

5. **Add the remote repository**
   ```bash
   git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPOSITORY_NAME.git
   ```
   Replace `YOUR_USERNAME` and `YOUR_REPOSITORY_NAME` with your actual GitHub username and repository name.

6. **Push to GitHub**
   ```bash
   git branch -M main
   git push -u origin main
   ```
   - You may be prompted to enter your GitHub credentials

### Step 3: Enable GitHub Pages

1. **Go to your repository on GitHub**
   - Navigate to your repository page on GitHub

2. **Open Settings**
   - Click on the "Settings" tab at the top of your repository

3. **Navigate to Pages**
   - Scroll down to the "Pages" section in the left sidebar
   - Click on "Pages" under "Code and automation"

4. **Configure the source**
   - Under "Source", select "Deploy from a branch"
   - Choose "main" as the branch
   - Select "/ (root)" as the folder
   - Click "Save"

5. **Wait for deployment**
   - GitHub will build and deploy your site (usually takes 1-2 minutes)
   - You'll see a message: "Your site is live at..."

### Step 4: Find Your Live URL

1. **Get your site URL**
   - After deployment, your site will be available at:
     ```
     https://YOUR_USERNAME.github.io/YOUR_REPOSITORY_NAME/
     ```
   - Example: `https://johndoe.github.io/mini-portfolio/`

2. **Access your site**
   - Click on the URL shown in the Pages settings
   - Or manually navigate to the URL in your browser

3. **Share your portfolio**
   - Your portfolio is now live and accessible to anyone with the URL!

### Updating Your Site

Whenever you make changes to your portfolio:

1. **Make your changes** to the HTML, CSS, or JavaScript files

2. **Commit and push**
   ```bash
   git add .
   git commit -m "Update portfolio content"
   git push
   ```

3. **Wait for deployment**
   - GitHub Pages will automatically rebuild your site
   - Changes typically appear within 1-2 minutes

## File Structure

```
mini-portfolio/
├── index.html          # Main HTML file
├── styles.css          # All CSS styles
├── script.js           # JavaScript for navigation and form validation
├── README.md           # This file
└── MOBILE_TESTING.md   # Mobile responsiveness testing guide
```

## Technologies Used

- **HTML5**: Structure and content
- **CSS3**: Styling, animations, and responsive design
- **JavaScript**: Interactive features, form validation, and navigation

## Browser Support

This portfolio is compatible with all modern browsers:
- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## Customization

To customize the portfolio for your own use:

1. **Update personal information**
   - Edit the name in the header and footer in `index.html`
   - Update the hero section text with your own introduction

2. **Modify project cards**
   - Edit the project titles, descriptions, and icons in the Projects section
   - Update the "View More" button links to point to your actual projects

3. **Update social links**
   - Replace the placeholder `#` links in the footer with your actual social media URLs

4. **Customize colors**
   - Edit the CSS variables in `styles.css` under `:root` to change the color scheme

5. **Update contact form**
   - Connect the form to a backend service or email service (currently shows success alert only)

## License

This project is open source and available for personal and commercial use.

## Contact

For questions or suggestions, feel free to reach out through the contact form on the portfolio!

---

**Happy coding! 🚀**

