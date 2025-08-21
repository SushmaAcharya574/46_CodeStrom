# SitePulse - Website Audit Platform

A comprehensive website auditing platform that evaluates websites for security vulnerabilities, performance bottlenecks, SEO issues, and accessibility compliance. SitePulse provides clear, actionable reports with business impact analysis and recommended fixes.

## 🚀 Features

- **Security Analysis**: Vulnerability scanning and security assessment
- **Performance Testing**: Google Lighthouse integration with Core Web Vitals
- **SEO Analysis**: Search engine optimization evaluation with website identification
- **Accessibility Compliance**: WCAG guidelines and usability testing
- **Business Impact Analysis**: ROI-focused recommendations and prioritization
- **Comprehensive Reporting**: Detailed technical analysis with actionable insights

## 🏗️ Frontend Architecture

### Technology Stack
- **React 18** - Modern React with hooks and functional components
- **React Router** - Client-side routing and navigation
- **Tailwind CSS** - Utility-first CSS framework for responsive design
- **Lucide React** - Beautiful, customizable icons
- **Local Storage** - Client-side data persistence (can be extended to backend API)

### Project Structure
```
src/
├── components/          # Reusable UI components
│   ├── ScoreCard.js    # Category score display component
│   ├── IssuesList.js   # Issues and problems list
│   ├── RecommendationsList.js  # Actionable recommendations
│   ├── MetricsChart.js # Performance metrics visualization
│   ├── Header.js       # Application header with navigation
│   ├── Footer.js       # Application footer
│   └── LoadingSpinner.js # Loading states and animations
├── pages/              # Main application pages
│   ├── HomePage.js     # Landing page with audit form
│   ├── AuditPage.js    # Audit configuration and execution
│   ├── ReportPage.js   # Comprehensive audit report display
│   └── NotFoundPage.js # 404 error page
├── utils/              # Utility functions and helpers
│   ├── api.js         # API communication functions
│   ├── validation.js  # Form validation utilities
│   └── formatters.js  # Data formatting helpers
├── styles/             # Global styles and CSS
│   └── index.css      # Tailwind CSS imports and custom styles
├── App.js             # Main application component with routing
└── index.js           # Application entry point
```

## 🛠️ Setup Instructions

### Prerequisites
- Node.js 16+ and npm
- Modern web browser
- Backend Flask server running (for full functionality)

### Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd SitePulse
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Start the development server**
   ```bash
   npm start
   ```

4. **Open your browser**
   Navigate to `http://localhost:3000`

### Environment Configuration

Create a `.env` file in the root directory:
```env
REACT_APP_API_URL=http://localhost:5000
REACT_APP_ENVIRONMENT=development
```

## 📱 Component Documentation

### Core Components

#### ScoreCard
Displays category scores with color-coded grades and icons.
```jsx
<ScoreCard
  title="Security"
  score={85}
  grade="B"
  icon={Shield}
  color="text-red-500"
  bgColor="bg-red-50"
/>
```

#### IssuesList
Renders prioritized issues with severity levels and descriptions.
```jsx
<IssuesList 
  issues={prioritizedIssues} 
  showCategory={true}
/>
```

#### RecommendationsList
Displays actionable recommendations with implementation details.
```jsx
<RecommendationsList 
  recommendations={recommendations}
  showPriority={true}
/>
```

### Page Components

#### HomePage
- Hero section with value proposition
- URL input form for website audits
- Feature highlights and benefits
- Call-to-action buttons

#### AuditPage
- Audit configuration form
- Progress tracking during analysis
- Real-time status updates
- Results summary and navigation

#### ReportPage
- Executive summary with overall grade
- Category breakdown and scores
- Detailed technical analysis
- Business impact assessment
- Actionable recommendations
- Export and sharing options

## 🎨 Styling Guidelines

### Design System
- **Colors**: Primary blue (#3b82f6), semantic colors for status
- **Typography**: Inter font family with consistent sizing
- **Spacing**: 4px grid system using Tailwind spacing utilities
- **Components**: Consistent card layouts and button styles

### Responsive Design
- Mobile-first approach
- Breakpoints: sm (640px), md (768px), lg (1024px), xl (1280px)
- Flexible grid layouts using Tailwind's responsive classes

### Accessibility
- Semantic HTML structure
- ARIA labels and roles
- Keyboard navigation support
- High contrast color schemes
- Screen reader compatibility

## 🔧 Development Workflow

### Code Style
- Functional components with hooks
- Consistent naming conventions
- JSDoc comments for complex functions
- ESLint configuration for code quality

### State Management
- React hooks for local state
- Context API for global state (if needed)
- Local storage for data persistence
- Clean separation of concerns

### Testing Strategy
- Component testing with React Testing Library
- Unit tests for utility functions
- Integration tests for user workflows
- Accessibility testing with axe-core

## 📊 Data Flow

### Audit Process
1. **User Input** → URL submission on HomePage
2. **Audit Execution** → API calls to backend services
3. **Data Processing** → Results aggregation and analysis
4. **Report Generation** → Structured report with insights
5. **Display** → Interactive report interface

### Data Structure
```javascript
{
  metadata: {
    url: "https://example.com",
    timestamp: "2024-01-01T00:00:00Z"
  },
  executive_summary: {
    overview: "Website analysis summary...",
    business_impact: "Impact on business metrics...",
    website_info: {
      company_name: "Example Corp",
      website_type: "E-commerce",
      industry: "Technology"
    }
  },
  overall_metrics: {
    grade: "B",
    overall_score: 78,
    category_scores: {
      security: { score: 85, grade: "B" },
      performance: { score: 72, grade: "C" },
      seo: { score: 88, grade: "B" },
      accessibility: { score: 65, grade: "D" }
    }
  },
  detailed_results: {
    security: { score: 85, details: {...} },
    performance: { score: 72, details: {...} },
    seo: { score: 88, details: {...} },
    accessibility: { score: 65, details: {...} }
  }
}
```

## 🚀 Deployment

### Build for Production
```bash
npm run build
```

### Deployment Options
- **Netlify**: Drag and drop build folder
- **Vercel**: Connect GitHub repository
- **AWS S3**: Static website hosting
- **Firebase Hosting**: Google's hosting platform

### Environment Variables
Set production environment variables:
```env
REACT_APP_API_URL=https://your-api-domain.com
REACT_APP_ENVIRONMENT=production
```

## 🔍 Troubleshooting

### Common Issues

#### Build Errors
- Clear `node_modules` and reinstall dependencies
- Check Node.js version compatibility
- Verify environment variable configuration

#### Runtime Errors
- Check browser console for error messages
- Verify backend API connectivity
- Ensure data structure matches expected format

#### Styling Issues
- Clear browser cache and hard refresh
- Verify Tailwind CSS compilation
- Check for CSS conflicts

### Debug Mode
Enable debug logging in development:
```javascript
console.log('Debug info:', data);
```

## 🤝 Contributing

### Development Setup
1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests if applicable
5. Submit a pull request

### Code Review
- Follow established patterns
- Include descriptive commit messages
- Test thoroughly before submission
- Ensure accessibility compliance

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.

## 🆘 Support

For support and questions:
- Create an issue in the repository
- Check the documentation
- Review troubleshooting section
- Contact the development team

---

**SitePulse** - Making website optimization accessible and actionable for everyone.
