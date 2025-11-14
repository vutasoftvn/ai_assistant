# AI Agents Development Log

This document tracks the development and architecture of the **Gemini Voice Chat AI Assistant** project, focusing on significant changes, features, and technical decisions.

## Project Overview

A cross-platform real-time voice interaction system that enables voice communication with AI models (specifically Google's Gemini), featuring:
- Real-time bidirectional audio streaming
- WebSocket-based communication
- Tool/function calling support (e.g., map generation)
- Clean architecture with separation of concerns

## Technology Stack

### Backend
- **Framework**: FastAPI with WebSockets
- **AI Model**: Google Gemini 2.0 Flash (Experimental)
- **Key Libraries**: websockets, asyncio
- **Architecture**: Service-oriented with routers, services, and tools

### Frontend
- **Framework**: Flutter (Dart 3.7.2+, Flutter 3.27.0+)
- **Architecture**: Clean Architecture with features-based organization
- **Audio**: flutter_sound for recording/playback
- **State Management**: Provider pattern with ChangeNotifier
- **Platforms**: Android, iOS, macOS, Windows, Linux, Web

## Initial Implementation (May 2025)

### Core Features Implemented

#### Backend Architecture

**1. WebSocket-Based Voice Service**
- **File**: `backend/app/services/voice_service.py`
- Bidirectional audio streaming between client and Gemini API
- Tool call handling and response routing
- Error recovery and connection management

**2. API Structure**
- Main FastAPI application with router-based organization
- WebSocket endpoint at `/ws/voice`
- Health check endpoint at root `/`
- Modular configuration via environment variables

**3. Tool Integration**
- **File**: `backend/app/tools/maps.py`
- Google Static Maps API integration
- Function declaration support for Gemini
- Dynamic map generation based on AI requests
- **File**: `backend/app/utils.py` - Map drawing utilities

**4. Configuration Management**
- **File**: `backend/app/config.py`
- Environment-based configuration
- API key management for Google AI and Maps
- Configurable host and WebSocket paths

#### Frontend Architecture

**1. Clean Architecture Implementation**
```
features/voice_chat/
├── data/           # Data sources and repositories
├── domain/         # Business logic and use cases
└── presentation/   # UI and state management
```

**2. Data Layer**
- **Audio Player**: `audio_player_datasource_impl.dart`
  - Real-time PCM audio playback
  - Queue-based audio frame management
  - Configurable sample rate and channels
  
- **Audio Recorder**: `audio_recorder_datasource_impl.dart`
  - Continuous audio capture
  - Permission handling integration
  - Stream-based audio frame delivery
  
- **WebSocket**: `websocket_datasource_impl.dart`
  - Connection management with automatic reconnection
  - Binary audio data transmission
  - JSON message handling for tool responses

**3. Domain Layer**
- **Entities**: `AudioFrame` class for audio data encapsulation
- **Use Cases** (8 total):
  - `InitialVoiceUseCase`: Initialize audio system
  - `StartVoiceUseCase`: Begin voice session
  - `StopVoiceUseCase`: End voice session
  - `DisposeVoiceUseCase`: Clean up resources
  - `AddAudioFrameVoiceUseCase`: Add received audio
  - `SendAudioFrameVoiceUseCase`: Send recorded audio
  - `StreamVoiceUseCase`: Stream incoming audio
  - `StreamRecordUseCase`: Stream recording data

**4. Presentation Layer**
- **Provider**: `VoiceChatProvider`
  - Orchestrates all use cases
  - Manages streaming state
  - Calculates RMS amplitude for visualization
  - Handles map tool responses
  
- **Widgets**:
  - `AnimatedBlob`: Visual feedback during voice interaction (219 lines)
  - `Waveform`: Real-time audio waveform visualization (163 lines)
  - `VoiceChatScreen`: Main UI for voice interactions

**5. Core Utilities**
- **Audio Processor**: PCM conversion and audio data handling
- **Permission Handler**: Microphone permission management across platforms
- **Config**: Centralized WebSocket URI configuration

### Key Technical Decisions

1. **Audio Format**: PCM 16-bit signed integers at 16kHz mono
   - Optimized for streaming and AI processing
   - Low latency with acceptable quality

2. **Communication Protocol**: WebSocket over HTTP
   - Real-time bidirectional communication
   - Lower overhead than REST for streaming
   - Native browser/platform support

3. **State Management**: Provider pattern
   - Simple and effective for Flutter
   - Good separation of concerns
   - Easy testing and maintenance

4. **Tool Calling Architecture**
   - Function declarations sent during setup
   - Asynchronous tool response handling
   - Extensible for additional tools

5. **Error Handling**
   - Graceful WebSocket disconnection handling
   - Audio session recovery mechanisms
   - Proper resource cleanup on dispose

### Platform Support

**Android**
- Custom Kotlin activity
- Audio permissions in manifest
- Gradle build configuration

**iOS**
- Swift AppDelegate
- Info.plist permissions
- Podfile dependencies

**macOS**
- SwiftUI-based window
- Entitlements for microphone
- Native app icon support

**Windows/Linux**
- CMake build system
- Native window management
- Plugin registration

**Web**
- Progressive Web App manifest
- Service worker support
- Responsive design

### Testing Infrastructure

**Backend**
- pytest configuration
- Conftest setup for fixtures
- Config and health check tests
- Test structure ready for expansion

**Frontend**
- Unit test structure for RunnerTests
- Test-ready architecture with dependency injection
- Mockable data sources and repositories

## Development Environment

### Backend Setup
```bash
# Virtual environment
python -m venv .venv
source .venv/bin/activate

# Dependencies
pip install -r requirements.txt

# Environment variables (.env)
google_api_key=<YOUR_KEY>
maps_api_key=<YOUR_KEY>

# Run server
uvicorn app.main:app --reload
```

### Frontend Setup
```bash
# Install dependencies
flutter pub get

# Configure WebSocket
# Edit: lib/core/config/voice_stream_config.dart
# Update: wsUri to your backend URL

# Run app
flutter run
```

### Docker Support
- Dockerfile provided for backend containerization
- Port 8000 exposure for API access

## Architecture Highlights

### Backend Flow
1. Client connects via WebSocket
2. Backend establishes connection to Gemini API
3. Audio data flows bidirectionally
4. Tool calls intercepted and processed locally
5. Responses routed back to client

### Frontend Flow
1. User grants microphone permission
2. Audio recording starts on button press
3. PCM frames sent via WebSocket
4. Received frames queued for playback
5. Visual feedback via waveform/blob animation
6. Map tools displayed when received

## Code Quality

### Backend
- Modular structure with clear separation
- Async/await throughout for performance
- Structured logging
- Type hints for maintainability

### Frontend
- Clean Architecture principles
- Dependency injection via constructors
- Stream-based reactive programming
- Consistent naming conventions
- Comments for complex logic

## Future Considerations

### Planned Features
- Chat transcript history
- AI voice customization
- Enhanced UI animations
- Better error state handling

### Technical Debt
- Add comprehensive test coverage
- Implement retry logic for network failures
- Add audio quality monitoring
- Optimize memory usage for long sessions

## File Statistics

**Total Files**: 203 files
**Backend**: 21 source files
**Frontend**: ~100 Dart files
**Platform-specific**: ~80 configuration/build files

---

*Last Updated: Initial commit (May 6, 2025)*
*Commit: 853398e - "Update agora_manager.dart"*

---

## Contributing

This document should be updated with each significant feature addition or architectural change. Focus on:
- New features and their implementation details
- Architecture decisions and rationale
- Breaking changes and migration paths
- Performance improvements
- Bug fixes for critical issues

---

*Generated with [Continue](https://continue.dev)*

*Co-Authored-By: Continue <noreply@continue.dev>*
