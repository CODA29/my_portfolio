# Personal Portfolio Website

A responsive personal portfolio website developed to showcase my background, technical skills, development projects, and professional interests as a web developer.

Built using HTML5, CSS3, and vanilla JavaScript, the website features interactive navigation, animated content, project showcases, and a contact form to provide visitors with an engaging way to explore my work and connect with me.

## Live Demo

**[Visit My Portfolio](https://coda29.github.io/my_portfolio/)**

## Project Overview

The purpose of this project was to design and develop a personal website that represents my professional identity and provides a central location for showcasing my development experience.

The website was built from scratch using core frontend technologies, with JavaScript handling interactive functionality and CSS providing custom layouts, animations, and responsive styling.

The project emphasizes clean interface design, user interaction, and accessibility across different screen sizes.

## Technologies Used

### Frontend
- **HTML5** – Structures the website's content and sections.
- **CSS3** – Handles custom styling, responsive layouts, transitions, and animations.
- **JavaScript (ES6+)** – Implements interactive functionality and dynamic user interface behavior.

### Libraries & External Resources
- **Typed.js** – Creates animated typing effects.
- **AOS (Animate On Scroll)** – Adds scroll-triggered animations.
- **Font Awesome** – Provides icons and visual elements.
- **Google Fonts** – Provides custom typography.

### Development Tools
- **Git & GitHub** – Version control and source code management.
- **Visual Studio Code** – Development environment.
- **Figma** – Used for design planning.

## Key Features

- **Responsive Design:** Adapts the website layout to desktop, tablet, and mobile devices.
- **Interactive Navigation:** Provides navigation between Home, About, Projects, and Contact sections.
- **Mobile Navigation:** Includes a collapsible navigation menu for smaller screens.
- **Animated Introduction:** Uses Typed.js to create dynamic introductory text.
- **Scroll Animations:** Integrates AOS to animate content as visitors navigate through the page.
- **About Section:** Introduces professional background, technical skills, and personal interests.
- **Project Showcase:** Displays development projects with links to source code and live applications.
- **Contact Form:** Allows visitors to submit messages through Formspree.
- **Email Validation:** Implements client-side email validation before form submission.
- **Scroll-to-Top Functionality:** Provides a convenient way to navigate back to the top of the page.
- **Social Media Integration:** Includes links to GitHub and LinkedIn profiles.

## Website Sections

The portfolio is organized into four main sections:

### 1. Home
Introduces the portfolio with an animated welcome message, personal branding, and interactive visual elements.

### 2. About
Provides an overview of my background, technical skills, interests, and professional development journey.

### 3. Projects
Showcases selected software development projects, including Damera Creatives, with links to their GitHub repositories and live demonstrations.

### 4. Contact
Includes a contact form that allows visitors to send messages, along with links to professional social profiles.

## Project Structure

```text
my_portfolio/
│
├── favicon/                  # Website favicon
│
├── image/                    # Images and visual assets
│
├── styles/                   # CSS stylesheets
│
├── index.html                # Main website structure
│
├── about.js                  # About section functionality
├── intro.js                  # Animated introduction
├── nav.js                    # Navigation functionality
├── scrollUp.js               # Scroll-to-top functionality
├── emailValidation.js        # Email input validation
├── sendEmail.js              # Contact form functionality
│
├── .gitattributes            # Git configuration
├── LICENSE                   # MIT License
└── README.md                 # Project documentation
```

## Getting Started

Since this project uses HTML, CSS, and vanilla JavaScript, there is no backend server or package installation required to run the website locally.

### Prerequisites

- A modern web browser.
- [Git](https://git-scm.com/) for cloning the repository.
- A code editor such as [Visual Studio Code](https://code.visualstudio.com/).

### Installation

**1. Clone the repository**

```bash
git clone https://github.com/CODA29/my_portfolio.git
```

**2. Navigate to the project directory**

```bash
cd my_portfolio
```

**3. Open the project**

Open the `index.html` file directly in your browser.

Alternatively, if you use Visual Studio Code, install the Live Server extension and launch the project using Live Server.

The website will be available locally in your browser.

## Contact Form

The portfolio includes a contact form integrated with **Formspree**.

Visitors can submit their name, email address, and message through the contact section. Client-side JavaScript handles email validation before the form is submitted to the configured Formspree endpoint.

## Deployment

The website is hosted using **GitHub Pages**.

Live website:

https://coda29.github.io/my_portfolio/

The project can be updated by pushing changes to the configured GitHub Pages deployment branch.

## Future Improvements

Potential enhancements for future development include:

- Refactoring JavaScript functionality into reusable modules.
- Improving accessibility and semantic HTML structure.
- Enhancing form validation and user feedback.
- Optimizing image assets and website loading performance.
- Adding additional development projects and technical accomplishments.
- Further improving mobile responsiveness and cross-browser compatibility.

## Author

**Dagmawi Megra**

- GitHub: [@CODA29](https://github.com/CODA29)

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.

