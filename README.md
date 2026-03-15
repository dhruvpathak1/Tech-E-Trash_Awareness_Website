# Tech-E Trash: For the E-Future Ahead

Tech-E Trash is a comprehensive web application designed to raise awareness about the global issue of electronic waste (e-waste) and promote responsible disposal practices. Developed as a web programming project, it provides an interactive platform to educate users on the environmental impact of discarded technology and helps them find local recycling centers.

## 🌟 Key Features

- **Interactive E-Waste Information**:
  - **Know Your Waste**: Get detailed information about specific electronic devices and their environmental impact.
  - **Journey of a Device**: An animated timeline depicting the lifecycle of electronic products.
  - **Impact of E-Waste**: Infographics and data-driven insights into the global e-waste crisis.
- **Live E-Waste Tracker**: A real-time API integration showing the global tonnage of e-waste dumped.
- **Recycler Locator**: Integration with Google My Maps API to display over 150 verified e-waste recycling locations across India.
- **AI Chatbot**: An on-page assistant to help users navigate and answer common e-waste questions.
- **Responsive Design**: Fully optimized for mobile, tablet, and desktop viewing.

## 🛠 Technical Stack

- **Frontend**: [Gatsby](https://www.gatsbyjs.com/) (React-based framework)
- **Styling**: Sass/SCSS, Bootstrap, Reactstrap
- **Backend**: PHP (for user authentication)
- **Database**: MySQL (managed via phpMyAdmin)
- **Deployment**: Heroku (original deployment)

## 📁 Project Structure

```text
.
├── backend/          # PHP scripts for user authentication (signin, signup)
├── docs/             # Project reports and documentation
├── src/
│   ├── components/   # Reusable React components
│   ├── images/       # Organized asset directory (team, carousel, logos, backgrounds, content, infographics)
│   ├── pages/        # Gatsby site pages (Home, About, Impact, Journey, Waste, etc.)
│   └── styles/       # Global and component-specific styles
├── static/           # Static assets like icons
├── gatsby-config.js  # Gatsby configuration
└── package.json      # Dependencies and scripts
```

## 🚀 Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) (v12 or higher recommended)
- [npm](https://www.npmjs.com/)
- A local PHP environment (e.g., XAMPP, WAMP) for backend features.

### Installation

1. Clone the repository:
   ```bash
   git clone <repository-url>
   cd tech-e-trash
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

### Running the Application

- **Development Server**:
  ```bash
  npm run develop
  ```
  The site will be available at `http://localhost:8000`.

- **Build for Production**:
  ```bash
  npm run build
  ```

- **Serve Production Build**:
  ```bash
  npm run serve
  ```

- **Backend (PHP/MySQL)**:
  Ensure your local server (like XAMPP) is running and the files in the `backend/` directory are accessible at `http://localhost/backend/`. You will need to set up a MySQL database named `somedatabasename` with a `signup` table as defined in the backend scripts.

## 🤝 Contributors

- **Shivansh Sharma**: Inventive student and cosmos admirer.
- **Shrey Thapar**: Goal-oriented student and sports enthusiast.
- **Dhruv Pathak**: Creative student and tech geek.

## 🔮 Future Scope

- **User Profiles**: Personalized dashboards for tracking individual recycling efforts.
- **NGO Event Hub**: A platform for NGOs to promote e-waste collection drives.
- **Pick-up Service**: Integration of a scheduled e-waste collection service.

---
*Created for a Greener Earth.*
