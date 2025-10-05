# 🚀 Circula - AI Mission Assistant for Mars Waste Recycling

**Circula** is a futuristic web application designed as an AI mission assistant for astronauts on Mars. Built like "JARVIS" for Tony Stark, it provides a multi-modal AI interface that oversees, manages, and explains waste recycling processes using plasma conversion technology.

![Circula AI Assistant](https://img.shields.io/badge/Status-Ready%20for%20Demo-brightgreen)
![React](https://img.shields.io/badge/React-18.2.0-blue)
![Three.js](https://img.shields.io/badge/Three.js-0.158.0-orange)
![TensorFlow.js](https://img.shields.io/badge/TensorFlow.js-4.15.0-yellow)

## 🌟 Features

### 🎯 Core Functionality
- **Futuristic Dashboard**: Real-time mission status, plasma reactor monitoring, and energy output displays
- **Voice Interaction**: Natural language commands and AI responses using Web Speech API
- **Computer Vision**: Live camera feed with object detection for waste identification
- **Waste Processing Simulation**: Advanced calculations for energy requirements and byproduct analysis
- **3D Holographic Reactor**: Interactive Three.js visualization with real-time status indicators
- **AI Personality**: Conversational Circula AI with dynamic responses and mission feedback

### 🎨 User Interface
- **Sci-Fi Inspired Design**: Dark theme with holographic-style panels
- **Responsive Layout**: Optimized for various screen sizes
- **Animated Elements**: Smooth transitions and futuristic effects
- **Real-time Status Indicators**: Color-coded system status (green/yellow/red)
- **Interactive Controls**: Touch-friendly interface with hover effects

### 🔊 Voice Commands
- "Circula, start waste processing"
- "Circula, show reactor status"
- "Circula, estimate energy output"
- "Circula, system status report"
- "Circula, optimize efficiency"

### 📷 Vision Mode
- Live webcam feed with scanning overlay
- Object detection for waste materials (fabric, metal, plastic, packaging)
- Real-time analysis with estimated output values
- Material breakdown visualization

## 🛠️ Technology Stack

- **Frontend**: React.js 18.2.0
- **3D Graphics**: Three.js with React Three Fiber
- **AI/ML**: TensorFlow.js for object detection
- **Styling**: Styled Components with CSS-in-JS
- **Animations**: Framer Motion
- **Charts**: Chart.js for data visualization
- **Voice**: Web Speech API (Recognition & Synthesis)
- **Camera**: getUserMedia API

## 📋 Prerequisites

Before running Circula, ensure you have the following installed:

### Required Software
1. **Node.js** (version 16.0 or higher)
   - Download from: https://nodejs.org/
   - Verify installation: `node --version`

2. **npm** (comes with Node.js)
   - Verify installation: `npm --version`

3. **Modern Web Browser** with support for:
   - WebRTC (for camera access)
   - Web Speech API (Chrome recommended)
   - WebGL (for 3D graphics)

### Browser Compatibility
- ✅ **Chrome 80+** (Recommended - full feature support)
- ✅ **Firefox 75+** (Good support, limited voice features)
- ✅ **Edge 80+** (Good support)
- ⚠️ **Safari 14+** (Limited voice and camera support)

## 🚀 Installation & Setup

### 1. Clone or Download the Project
```bash
# If using Git
git clone <repository-url>
cd circulas

# Or download and extract the ZIP file
```

### 2. Install Dependencies
```bash
npm install
```

This will install all required packages:
- React and React DOM
- Three.js and React Three Fiber
- TensorFlow.js
- Styled Components
- Framer Motion
- Chart.js
- Axios (for future API integration)

### 3. Start the Development Server
```bash
npm start
```

The application will automatically open in your browser at `http://localhost:3000`

### 4. Grant Permissions
When prompted, allow:
- **Camera access** for vision mode
- **Microphone access** for voice commands

## 🎮 Usage Guide

### Getting Started
1. **Launch the Application**: Open your browser and navigate to the local server
2. **Grant Permissions**: Allow camera and microphone access when prompted
3. **Explore the Interface**: Familiarize yourself with the dashboard and controls

### Using Voice Commands
1. Click the **"Activate Voice"** button in the Voice Interface panel
2. Wait for the "Listening..." indicator
3. Speak clearly: "Circula, [your command]"
4. Listen to Circula's response

### Vision Mode
1. Click **"Start Camera"** in the Camera Vision panel
2. Point your camera at waste materials
3. Wait for object detection results
4. View analysis data and estimated outputs

### Waste Processing
1. Enter waste data in the **Waste Processor** panel:
   - Mass (kg)
   - Type (organic, plastic, metal, fabric)
   - Moisture content (%)
2. Click **"Start Processing"**
3. Monitor progress in the **3D Reactor Visualization**
4. View results in the **Dashboard**

### AI Interaction
1. Use the **Circula AI Assistant** panel for conversations
2. Ask questions about system status, efficiency, or mission parameters
3. Use quick action buttons for common queries
4. Type custom messages for detailed assistance

## 🎯 Demo Mode

For NASA Space Apps judges and demonstrations:

### Sample Waste Inputs
1. **Organic Waste**: 2.5kg, 15% moisture → ~3.2 kWh output
2. **Plastic Bottles**: 1.8kg, 5% moisture → ~4.1 kWh output
3. **Metal Scraps**: 3.2kg, 2% moisture → ~2.8 kWh output
4. **Mixed Fabric**: 1.5kg, 12% moisture → ~2.1 kWh output

### Voice Demo Commands
- "Circula, system status report"
- "Circula, start waste processing"
- "Circula, show energy efficiency"
- "Circula, optimize reactor parameters"

### Vision Demo
- Use printed images or real objects for detection
- Test with different materials (plastic bottles, metal cans, fabric)
- Observe real-time analysis and classification

## 🔧 Configuration

### Customizing AI Responses
Edit `src/components/CirculaAI.js` to modify:
- AI personality traits
- Response patterns
- Command recognition
- Conversation flow

### Adjusting Processing Parameters
Modify `src/components/WasteProcessor.js` for:
- Energy calculation formulas
- Processing time estimates
- Byproduct ratios
- Efficiency factors

### 3D Reactor Customization
Update `src/components/ReactorVisualization.js` to change:
- Reactor appearance
- Animation speeds
- Particle effects
- Status indicators

## 🚨 Troubleshooting

### Common Issues

**Camera Not Working**
- Ensure HTTPS or localhost (required for camera access)
- Check browser permissions
- Try refreshing the page
- Use Chrome for best compatibility

**Voice Commands Not Recognized**
- Speak clearly and slowly
- Ensure microphone permissions are granted
- Use Chrome browser (best Web Speech API support)
- Check for background noise

**3D Reactor Not Loading**
- Verify WebGL support in browser
- Update graphics drivers
- Try disabling browser extensions
- Check console for Three.js errors

**Performance Issues**
- Close unnecessary browser tabs
- Reduce 3D quality settings
- Disable particle effects if needed
- Use a modern computer with dedicated graphics

### Browser Console Errors
Open Developer Tools (F12) and check the Console tab for detailed error messages.

## 🔮 Future Enhancements

### Planned Features
- **Backend API**: Node.js/Python Flask server for advanced calculations
- **Gesture Recognition**: Hand gesture controls for pause/start
- **AR Hologram Mode**: Augmented reality reactor display
- **Ambient Sound Effects**: Immersive audio feedback
- **Multi-language Support**: International astronaut crews
- **Data Export**: Mission reports and analytics

### Advanced Integrations
- **Real Sensor Data**: Integration with actual Mars mission sensors
- **Machine Learning**: Improved object detection with custom models
- **Cloud Sync**: Mission data synchronization across devices
- **VR Support**: Virtual reality interface for immersive control

## 📊 Technical Architecture

```
src/
├── components/
│   ├── Dashboard.js          # Mission status and metrics
│   ├── VoiceInterface.js     # Speech recognition/synthesis
│   ├── CameraVision.js       # Computer vision and detection
│   ├── WasteProcessor.js     # Processing controls and calculations
│   ├── ReactorVisualization.js # 3D reactor model
│   └── CirculaAI.js         # AI personality and chat
├── App.js                   # Main application component
├── App.css                  # Component-specific styles
├── index.js                 # React entry point
└── index.css               # Global styles and animations
```

## 🤝 Contributing

This project was developed for NASA Space Apps Challenge. For improvements or bug fixes:

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## 📄 License

This project is developed for educational and demonstration purposes as part of NASA Space Apps Challenge.

## 🙏 Acknowledgments

- **NASA Space Apps Challenge** for the inspiration
- **React.js Team** for the excellent framework
- **Three.js Community** for 3D graphics capabilities
- **TensorFlow.js Team** for machine learning in the browser
- **Web Speech API** for voice interaction capabilities

---

**Built with ❤️ for Mars Mission Success**

*Circula - Your AI companion for sustainable space exploration*