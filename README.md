# Weather Parade 🌦️

**Will It Rain On My Parade?** - A modern, accessible weather forecast application built for the NASA Space Apps Challenge 2025.

## Features ✨

- **Real-time Weather Forecasts**: Get detailed hourly weather data for any city worldwide
- **Interactive City Search**: Smart autocomplete with city suggestions powered by OpenStreetMap
- **Satellite Imagery**: NASA GIBS MODIS Terra satellite overlays on interactive maps
- **Data Visualization**: Beautiful charts showing temperature and precipitation trends
- **Data Export**: Download weather data in CSV or JSON formats
- **Accessibility First**: Full keyboard navigation, screen reader support, and ARIA compliance
- **Responsive Design**: Optimized for desktop, tablet, and mobile devices
- **Offline-Ready**: Smart caching system for improved performance

## Technology Stack 🛠️

### Frontend
- **HTML5** with semantic markup and accessibility features
- **CSS3** with modern responsive design and CSS Grid/Flexbox
- **Vanilla JavaScript** (ES6+) with modern APIs
- **Chart.js** for data visualization
- **Leaflet** for interactive maps

### Backend
- **Node.js** with Express.js
- **ES Modules** for modern JavaScript syntax
- **CORS** enabled for cross-origin requests

### APIs & Data Sources
- **Open-Meteo API** - Free weather forecasting (no API key required)
- **OpenStreetMap Nominatim** - City search and geocoding
- **NASA GIBS** - Satellite imagery overlays

## Installation & Setup 🚀

### Prerequisites
- Node.js (v16 or higher)
- npm (comes with Node.js)

### Quick Start
1. **Clone or download the project**
   ```bash
   git clone <repository-url>
   cd nasa2
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Start the server**
   ```bash
   npm start
   ```

4. **Open your browser**
   Navigate to `http://localhost:5000`

### Development Mode
```bash
npm run dev
```

## Usage Guide 📖

### Basic Weather Search
1. **Enter a City**: Type at least 2 characters in the city search field
2. **Select from Suggestions**: Use mouse or arrow keys to select a city
3. **Choose a Date**: Select any date within the next 5 days
4. **Check Weather**: Click "Check Weather" to get the forecast

### Keyboard Navigation
- **Arrow Keys**: Navigate through city suggestions
- **Enter**: Select highlighted suggestion or submit form
- **Escape**: Close suggestions dropdown
- **Tab**: Navigate through form elements

### Accessibility Features
- Full screen reader support with ARIA labels
- Keyboard-only navigation
- High contrast focus indicators
- Live regions for dynamic content announcements
- Semantic HTML structure

### Data Export
- **CSV Format**: Structured data for spreadsheet applications
- **JSON Format**: Raw data for developers and analysis tools

## API Endpoints 🔌

### Weather Data
```
GET /api/weather?lat={latitude}&lon={longitude}&timezone={timezone}
```

### Health Check
```
GET /api/health
```

## Browser Support 🌐

- **Modern Browsers**: Chrome 90+, Firefox 88+, Safari 14+, Edge 90+
- **Mobile Browsers**: iOS Safari 14+, Chrome Mobile 90+
- **Accessibility**: WCAG 2.1 AA compliant

## Performance Optimizations ⚡

- **API Caching**: 5-minute cache for city searches, 10-minute cache for weather data
- **Debounced Search**: 300ms delay to reduce API calls during typing
- **Request Timeouts**: 8s for city search, 15s for weather data
- **Error Recovery**: Comprehensive error handling with user-friendly messages
- **Lazy Loading**: Charts and maps load only when needed

## Contributing 🤝

This project was built for the NASA Space Apps Challenge 2025. Contributions are welcome!

### Code Style
- Use ES6+ features and modern JavaScript
- Follow semantic HTML principles
- Maintain accessibility standards
- Write descriptive commit messages

### Testing
Before submitting changes:
1. Test on multiple browsers
2. Verify keyboard navigation works
3. Check screen reader compatibility
4. Test responsive design on various screen sizes

## License 📄

This project is licensed under the ISC License - see the package.json file for details.

## Acknowledgments 🙏

- **NASA GIBS** for satellite imagery data
- **Open-Meteo** for free weather API access
- **OpenStreetMap** for geocoding services
- **NASA Space Apps Challenge** for the inspiration

## Troubleshooting 🔧

### Common Issues

**City search not working?**
- Check internet connection
- Ensure you're typing at least 2 characters
- Try a different city name

**Weather data not loading?**
- Verify the selected date is within 5 days
- Check if city was properly selected
- Clear browser cache and try again

**Map not displaying?**
- Check browser console for errors
- Ensure JavaScript is enabled
- Try refreshing the page

### Error Messages
The application provides detailed error messages for:
- Network connectivity issues
- Invalid city selections
- API timeout problems
- Invalid date selections

## Architecture Notes 🏗️

### Client-Side Architecture
- Modular JavaScript with clear separation of concerns
- Event-driven programming with proper error boundaries
- Responsive CSS with mobile-first approach
- Progressive enhancement principles

### Server Architecture
- RESTful API design
- Comprehensive error handling
- Static file serving with proper headers
- Health monitoring endpoint

### Data Flow
1. User input → Debounced search → Cached city lookup
2. City selection → Coordinate extraction → Weather API call
3. Weather data → Processing → Chart/Map rendering
4. Export functionality → Data formatting → File download

---

**Built with ❤️ for NASA Space Apps Challenge 2025**

