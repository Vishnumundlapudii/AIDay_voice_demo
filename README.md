# Voice AI Assistant Demo

A real-time voice assistant application featuring speech-to-text, AI response generation, and text-to-speech capabilities with advanced voice activity detection and conversation interruption support.

## Features

🎤 **Real-time Voice Interaction** - Natural conversation flow with WebSocket streaming
🗣️ **Voice Activity Detection** - Smart speech detection with configurable sensitivity
⚡ **Conversation Interruption** - Interrupt the AI anytime during response
🧠 **AI-Powered Responses** - Powered by LLaMA 3.3 70B model
🔊 **High-Quality Speech Synthesis** - Natural-sounding text-to-speech
🌐 **Modern Web Interface** - Responsive UI with real-time status updates

## Technology Stack

- **Backend**: FastAPI with WebSocket support
- **Speech-to-Text**: Whisper API
- **Language Model**: LLaMA 3.3 70B Instruct
- **Text-to-Speech**: Custom TTS API
- **Frontend**: HTML5 with WebSocket client
- **Audio Processing**: NumPy with real-time VAD

## Prerequisites

- Python 3.10+ (tested with Python 3.12.3)
- Access to E2E Networks AI services
- Microphone and speakers/headphones
- Modern web browser with WebRTC support

## Installation

### 1. Clone the Repository

```bash
git clone <your-repository-url>
cd VoiceAI_demo
```

### 2. Create Python Virtual Environment

```bash
# Create virtual environment
python -m venv venv

# Activate virtual environment
# On macOS/Linux:
source venv/bin/activate
# On Windows:
venv\Scripts\activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

## Configuration

### 1. Environment Setup

Copy the example environment file and configure your API endpoints:

```bash
cp .env.example .env
```

### 2. Configure API Endpoints

Edit the `.env` file with your actual API endpoints and credentials:

```env
# API Endpoints - Replace with your actual endpoints
WHISPER_API=http://your-whisper-endpoint:8000/transcribe
TTS_API=http://your-tts-endpoint:8000/v1/audio/speech
LLAMA_BASE_URL=https://your-llama-endpoint/v1

# Authentication Token - Your E2E Networks token
E2E_TOKEN=your-e2e-networks-token-here

# Model Configuration
LLAMA_MODEL=meta-llama/Llama-3.3-70B-Instruct
```

### 3. Voice Activity Detection Tuning

The VAD sensitivity can be adjusted in `config_clean.py`:

```python
# Adjust this value based on your microphone sensitivity
VAD_ENERGY_THRESHOLD = 1200.0  # Higher = less sensitive, Lower = more sensitive
```

## Running the Application

### Option 1: WebSocket Demo (Recommended)

This is the main demo application with real-time features:

```bash
python working_voice_demo.py
```

### Option 2: REST API Server

Alternative implementation using REST endpoints:

```bash
python server_enhanced.py
```

### Access the Application

Open your web browser and navigate to:
```
http://localhost:8080
```

## Usage

### Basic Operation

1. **Grant Microphone Permission** - Your browser will request microphone access
2. **Start Speaking** - The VAD will automatically detect when you speak
3. **Wait for Response** - The AI will process your speech and respond with audio
4. **Interrupt Anytime** - Start speaking to interrupt the AI's response

### Status Indicators

- 🎤 **Ready for input** - System is listening for speech
- 👂 **Listening...** - Speech detected, recording
- 📝 **Transcribing** - Converting speech to text
- 🤔 **Thinking** - AI generating response
- 🔊 **Speaking** - AI response playing (interruptible)

### Configuration Parameters

Key parameters in `config_clean.py`:

| Parameter | Description | Default |
|-----------|-------------|---------|
| `VAD_ENERGY_THRESHOLD` | Speech detection sensitivity | 1200.0 |
| `END_OF_SPEECH_THRESHOLD` | Silence duration before processing | 2.0s |
| `LLM_MAX_TOKENS` | Maximum response length | 150 |
| `LLM_TEMPERATURE` | AI creativity level | 0.7 |

## Utility Scripts

### Warm-up Models

Pre-load models for faster initial response:

```bash
python warmup_models.py
```

### Demo Preparation

Set up demo environment with optimal settings:

```bash
python prepare_demo.py
```

### Configuration Verification

Check your configuration settings:

```bash
python config_clean.py
```

## Troubleshooting

### Common Issues

**1. Microphone Not Working**
- Ensure browser has microphone permissions
- Check system microphone settings
- Try refreshing the page

**2. No Speech Detected**
- Adjust `VAD_ENERGY_THRESHOLD` in `config_clean.py`
- Check microphone volume levels
- Ensure quiet environment

**3. API Connection Errors**
- Verify `.env` file configuration
- Check API endpoint URLs
- Validate authentication tokens
- Ensure network connectivity

**4. Audio Quality Issues**
- Use a quality USB microphone
- Minimize background noise
- Adjust VAD threshold if needed

### Debug Mode

Enable debug logging by setting these flags in `config_clean.py`:

```python
DEBUG_VAD = True      # Enable VAD debug logging
DEBUG_AUDIO = True    # Enable audio debug logging
DEBUG_LLM = True      # Enable LLM debug logging
```

### Performance Optimization

**For Better Latency:**
- Use a dedicated microphone
- Ensure stable internet connection
- Run on local network when possible
- Consider reducing `LLM_MAX_TOKENS` for faster responses

**For Better Accuracy:**
- Speak clearly and at moderate pace
- Use a quiet environment
- Position microphone appropriately
- Adjust VAD threshold for your voice

## API Endpoints

### Health Check
```
GET /health
```

### WebSocket Connection
```
WS /ws
```

## Security Notes

- Never commit `.env` files to version control
- Use environment variables for all sensitive configuration
- Regularly rotate API tokens
- Implement proper authentication for production use

## Development

### Project Structure

```
VoiceAI_demo/
├── working_voice_demo.py    # Main WebSocket application
├── server_enhanced.py       # REST API alternative
├── config_clean.py          # Unified configuration
├── requirements.txt         # Python dependencies
├── .env.example            # Environment template
├── web/
│   └── index.html          # Web interface
└── utility scripts...
```

### Adding Features

1. Modify `config_clean.py` for new parameters
2. Update the appropriate server file
3. Test with the web interface
4. Update documentation

## License

[Add your license information here]

## Support

For issues related to:
- E2E Networks API access: Contact E2E Networks support
- Application bugs: Create an issue in this repository
- Feature requests: Submit a feature request

---

**Note**: This application requires active API subscriptions for Whisper, LLaMA, and TTS services through E2E Networks or compatible providers.