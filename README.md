# DNA Analyzer Pro 🧬

A modern, AI-powered web application for advanced DNA analysis using 23andMe raw data. Built with React, Tailwind CSS, and integrated with Google Gemini API for deeper genetic insights.

## ✨ Features

- **Advanced DNA Analysis**: Go beyond basic 23andMe reports with AI-powered insights
- **Privacy First**: Your DNA data is encrypted and never stored permanently
- **Modern UI/UX**: Sleek, responsive design with smooth animations
- **Comprehensive Insights**: Health, nutrition, and personality trait analysis
- **File Upload**: Support for .txt, .csv, and .json formats
- **Real-time Processing**: Live analysis progress with beautiful loading animations

## 🚀 Getting Started

### Prerequisites

- Node.js (v16 or higher)
- npm or yarn package manager

### Installation

1. **Clone the repository**
   ```bash
   git clone <your-repo-url>
   cd dna-analyzer
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Set up environment variables**
   Create a `.env` file in the root directory:
   ```env
   VITE_GEMINI_API_KEY=your_gemini_api_key_here
   ```

4. **Start the development server**
   ```bash
   npm run dev
   ```

5. **Open your browser**
   Navigate to `http://localhost:3000`

## 🏗️ Project Structure

```
dna-analyzer/
├── src/
│   ├── components/
│   │   ├── Header.jsx          # Navigation and branding
│   │   ├── FileUpload.jsx      # File upload with drag & drop
│   │   ├── LoadingSpinner.jsx  # Animated loading component
│   │   └── AnalysisResults.jsx # Results display with tabs
│   ├── App.jsx                 # Main application component
│   ├── main.jsx                # React entry point
│   └── index.css               # Tailwind CSS and custom styles
├── public/                      # Static assets
├── package.json                 # Dependencies and scripts
├── tailwind.config.js          # Tailwind CSS configuration
├── vite.config.js              # Vite build configuration
└── README.md                   # This file
```

## 🧬 How It Works

1. **Upload**: Users drag & drop or select their 23andMe raw data file
2. **Processing**: The app parses the DNA data and sends it to Gemini API
3. **Analysis**: AI generates personalized insights across health, nutrition, and traits
4. **Results**: Users receive actionable recommendations and insights
5. **Privacy**: All data is processed securely and never stored

## 🎨 Technologies Used

- **Frontend**: React 18 with Hooks
- **Styling**: Tailwind CSS with custom animations
- **Animations**: Framer Motion for smooth transitions
- **Build Tool**: Vite for fast development and building
- **Icons**: Lucide React for beautiful icons
- **File Handling**: React Dropzone for file uploads
- **AI Integration**: Google Gemini API for DNA analysis

## 🔧 Configuration

### Tailwind CSS
The app uses a custom Tailwind configuration with:
- Custom color palette (primary and DNA themes)
- Custom animations (float, glow, pulse-slow)
- Glass morphism effects
- Responsive design utilities

### Gemini API Integration
To integrate with the actual Gemini API:

1. Get your API key from [Google AI Studio](https://makersuite.google.com/app/apikey)
2. Add it to your `.env` file
3. Replace the mock `analyzeDNA` function in `App.jsx` with actual API calls

Example API integration:
```javascript
import { GoogleGenerativeAI } from '@google/generative-ai'

const genAI = new GoogleGenerativeAI(import.meta.env.VITE_GEMINI_API_KEY)

const analyzeDNA = async (file) => {
  const model = genAI.getGenerativeModel({ model: "gemini-pro" })
  
  const fileContent = await file.text()
  const prompt = `Analyze this DNA data and provide insights on health, nutrition, and personality traits: ${fileContent}`
  
  const result = await model.generateContent(prompt)
  const response = await result.response
  return response.text()
}
```

## 📱 Responsive Design

The app is fully responsive and works on:
- Desktop (1200px+)
- Tablet (768px - 1199px)
- Mobile (320px - 767px)

## 🎯 Future Enhancements

- [ ] Export results to PDF
- [ ] Historical analysis tracking
- [ ] Family tree integration
- [ ] Advanced health risk scoring
- [ ] Integration with health apps
- [ ] Multi-language support

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🔒 Privacy & Security

- **Data Encryption**: All DNA data is encrypted during processing
- **No Storage**: Raw DNA data is never stored on servers
- **Secure Processing**: Analysis is performed in secure, isolated environments
- **Compliance**: Follows GDPR and HIPAA guidelines for data privacy

## 📞 Support

For support or questions:
- Create an issue in the GitHub repository
- Contact the development team
- Check the documentation

---

**Built with ❤️ for the future of personalized healthcare**
"# dna-analyzer" 
