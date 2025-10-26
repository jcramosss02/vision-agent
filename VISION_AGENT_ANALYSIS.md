# Vision Agent - Screen Sharing AI Assistant

## Project Overview

**Vision Agent** is a sophisticated screen-sharing application that enables AI-powered assistance through real-time visual interaction. The system combines computer vision, speech processing, and conversational AI to create an intelligent agent that can see your screen and provide contextual guidance.

### Key Features

- **Multi-Model Support**: Compatible with GPT-4 Vision, LLaVA v1.5 13B, and BakLLaVA models
- **Real-time Screen Capture**: Continuous screen monitoring with 2-second intervals
- **Voice Interaction**: Speech-to-text using Whisper and text-to-speech capabilities
- **Voice Activity Detection (VAD)**: Intelligent speech detection and processing
- **Streaming Responses**: Real-time AI responses with audio playback
- **Cross-platform**: Works on various operating systems with Docker support

## Architecture

### Backend (Python/FastAPI)

The backend serves as the AI processing engine:

```
/backend/
├── app/
│   ├── main.py              # FastAPI application entry point
│   ├── api_models.py        # Pydantic models for API requests
│   ├── prompts.py           # System prompts for AI models
│   ├── utils.py             # Utility functions
│   └── providers/           # AI model integrations
│       ├── openai.py        # GPT-4 Vision integration
│       ├── llava.py         # LLaVA model integration
│       └── bakllava_gguf.py # BakLLaVA GGUF model integration
├── Dockerfile               # GPU-enabled container
├── Dockerfile.gguf          # CPU-optimized container for Mac M-series
├── server.py                # Uvicorn server wrapper
└── scripts/
    └── start.sh            # Docker initialization script
```

#### API Endpoints

**POST /response/{type}**
- `type`: Model selection (`openai`, `llava`, `bakllava`)
- Accepts conversation history, images, and API tokens
- Returns streaming responses with text and audio data

#### Model Providers

1. **OpenAI Provider** (`openai.py`)
   - Uses GPT-4 Vision Preview
   - Integrates OpenAI TTS for voice responses
   - Requires OpenAI API key

2. **LLaVA Provider** (`llava.py`)
   - Self-hosted LLaVA v1.5 13B model
   - Runs on GPU with 4-bit quantization
   - Uses model worker/controller architecture

3. **BakLLaVA GGUF Provider** (`bakllava_gguf.py`)
   - Quantized model for CPU inference
   - Optimized for Apple Silicon (Mac M-series)
   - Uses GGUF format for efficient loading

### Frontend (NuxtJS/Vue.js)

The client provides an intuitive user interface:

```
/client/
├── pages/
│   └── index.vue            # Main application interface
├── composables/
│   ├── useSpeechToText.js   # Voice input handling
│   ├── useTextToSpeech.js   # Voice output handling
│   └── useAudio.js          # Audio processing utilities
├── utils/
│   └── transcribers.js      # Whisper integration
├── whisper/                 # Whisper model files
├── package.json             # Dependencies and scripts
└── nuxt.config.js          # Application configuration
```

#### Key Components

1. **Voice Activity Detection (VAD)**
   - Uses `@ricky0123/vad-web` for browser-based speech detection
   - Automatically starts/stops recording based on voice activity
   - Configurable sensitivity and redemption frames

2. **Screen Capture**
   - Uses `getDisplayMedia()` API for screen sharing
   - Captures frames every 2 seconds
   - Converts to base64 images for AI processing

3. **Whisper Integration**
   - Browser-based speech-to-text using `whisper-turbo`
   - Real-time transcription without server dependency
   - WASM-based for client-side processing

4. **Audio Visualization**
   - SiriWave integration for visual feedback
   - Real-time frequency analysis
   - Different colors for input/output states

## Technical Implementation

### Screen Capture Mechanism

```javascript
// Capture display media
const display = await navigator.mediaDevices.getDisplayMedia(displayMediaOptions);
const track = display.getVideoTracks()[0];
const frame = new ImageCapture(track);

// Regular frame capture
setInterval(async function () {
  const imageBitmap = await frame.grabFrame();
  ctx.drawImage(imageBitmap, 0, 0, canvas.width, canvas.height);
  const imageDataUrl = canvas.toDataURL('image/png');
  currentEncodedImage.push(imageDataUrl);
}, 2000);
```

### Voice Processing Pipeline

1. **Voice Activity Detection**: Detects when user starts/stops speaking
2. **Audio Capture**: Records microphone input during speech
3. **Speech-to-Text**: Converts audio to text using Whisper
4. **AI Processing**: Sends text + screen images to AI model
5. **Text-to-Speech**: Converts AI response to audio
6. **Audio Playback**: Plays response audio with visual feedback

### Streaming Response Handling

The system uses a custom streaming protocol:

```javascript
// Server sends data as JSON chunks separated by null bytes
response.forEach(chunk => {
  if (chunk.endsWith('\x00')) {
    const data = JSON.parse(chunk.replace('\x00', ''));
    const audioBuffer = base64ToAudioBuffer(data.audio);
    playAudioBuffer(audioBuffer);
  }
});
```

## Docker Configuration

### GPU-Enabled Container (Dockerfile)

- Ubuntu base with Python 3.10
- Installs BakLLaVA and dependencies
- Requires NVIDIA GPU support
- Downloads and runs LLaVA model with 4-bit quantization

**Build & Run:**
```bash
docker build -f Dockerfile -t vision-agent .
docker run -p 8000:8000 -v $(pwd)/models:/root/.cache/ --gpus all vision-agent
```

### CPU-Optimized Container (Dockerfile.gguf)

- Designed for Apple Silicon Macs
- Uses quantized GGUF models
- No GPU requirements
- Smaller memory footprint

**Build & Run:**
```bash
docker build -f Dockerfile.gguf -t vision-agent-gguf .
docker run -p 8000:8000 -v <path_to_models>:/model/download/ vision-agent-gguf
```

## Setup Instructions

### Prerequisites

- Docker with GPU support (for LLaVA) or Docker Desktop (for GGUF)
- Node.js 18+ and npm
- OpenAI API key (for GPT-4 Vision)

### Backend Setup

1. **Clone and navigate:**
   ```bash
   git clone <repository>
   cd backend/
   ```

2. **Create environment file:**
   ```bash
   cp .env.example .env
   # Edit .env with your configuration
   ```

3. **Choose deployment method:**

   **For GPU systems:**
   ```bash
   docker build -f Dockerfile -t vision-agent .
   docker run -p 8000:8000 --gpus all vision-agent
   ```

   **For CPU/Mac systems:**
   ```bash
   # Download BakLLaVA GGUF models from HuggingFace
   docker build -f Dockerfile.gguf -t vision-agent-gguf .
   docker run -p 8000:8000 -v ./models:/model/download/ vision-agent-gguf
   ```

### Frontend Setup

1. **Navigate and install:**
   ```bash
   cd client/
   npm install
   ```

2. **Configure environment:**
   ```bash
   cp .env.example .env
   # Set BACKEND_IP to your backend URL
   ```

3. **Development server:**
   ```bash
   npm run dev
   ```

4. **Access application:**
   - Open browser to `http://localhost:3000`
   - Grant screen sharing and microphone permissions
   - Enter OpenAI API key if using GPT-4 Vision

## Usage Guide

### Basic Operation

1. **Start Session**
   - Click "Start" button
   - Allow screen sharing and microphone access
   - Wait for VAD initialization

2. **Interact with AI**
   - Speak your question or request
   - AI will analyze your screen and provide contextual responses
   - Responses are delivered as both text and audio

3. **Monitor Performance**
   - Vision Latency: Time to generate text response
   - Voice Latency: Time to generate audio response

### Model Selection

- **GPT-4 Vision**: Most capable, requires API key, cloud-based
- **LLaVA v1.5 13B**: Self-hosted, GPU required, good performance
- **BakLLaVA GGUF**: CPU-friendly, quantized, lower resource usage

## Performance Considerations

### Latency Optimization

- **Frame Rate**: 2-second intervals balance responsiveness and processing load
- **Image Compression**: PNG format with automatic sizing
- **Streaming Audio**: Chunked responses reduce perceived latency
- **VAD Tuning**: Configurable sensitivity for different environments

### Resource Usage

- **GPU Memory**: LLaVA requires ~8GB VRAM with 4-bit quantization
- **CPU Usage**: GGUF models are CPU-intensive but manageable
- **Network**: Minimal bandwidth for self-hosted models
- **Storage**: Model files range from 2GB (GGUF) to 13GB (full LLaVA)

## Security & Privacy

### Data Handling

- Screen captures are processed in real-time, not stored
- Audio is transcribed locally using Whisper
- OpenAI integration sends data to external servers
- Self-hosted models keep all data local

### Permissions Required

- **Screen Recording**: Essential for visual analysis
- **Microphone Access**: Required for voice interaction
- **Network Access**: For API calls and model downloads

## Troubleshooting

### Common Issues

1. **VAD Not Initializing**
   - Check microphone permissions
   - Ensure HTTPS connection for WebRTC
   - Wait for model downloads to complete

2. **Screen Capture Failing**
   - Grant screen recording permissions
   - Try selecting specific application window
   - Refresh browser if capture stops

3. **Model Loading Errors**
   - Check Docker container logs: `docker logs <container_id>`
   - Verify GPU drivers for CUDA containers
   - Ensure sufficient disk space for model files

4. **Audio Playback Issues**
   - Check browser audio permissions
   - Verify audio device selection
   - Test with different browsers

### Performance Optimization

- **Reduce Frame Rate**: Increase capture interval for slower systems
- **Lower Resolution**: Resize screen before capture
- **Use GGUF Models**: For systems without dedicated GPUs
- **Browser Choice**: Chrome generally provides best WebRTC support

## Development Notes

### Code Structure

The application follows a modular architecture:
- **Backend**: Clean separation of model providers
- **Frontend**: Composable-based Vue.js architecture
- **Configuration**: Environment-based settings
- **Containerization**: Docker for consistent deployment

### Extension Points

- **New Model Integration**: Add providers in `/backend/app/providers/`
- **Custom Transcription**: Implement in `/client/utils/transcribers.js`
- **UI Themes**: Extend Tailwind/DaisyUI configuration
- **Audio Processing**: Customize in `/client/composables/useAudio.js`

### Testing Considerations

- Test across different browsers and operating systems
- Verify model performance with various screen content
- Check latency under different network conditions
- Validate audio quality across different environments

This Vision Agent represents a sophisticated integration of modern web technologies, AI models, and real-time communication protocols to create an intelligent screen-sharing assistant.
