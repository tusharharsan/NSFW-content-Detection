# NSFW Video Moderation System

A powerful AI-driven video content moderation system that automatically detects and filters explicit content in video uploads. Built with YOLO deep learning models and Streamlit for a user-friendly interface.

## 🚀 Features

- **Real-time Video Analysis**: Process videos frame-by-frame to detect explicit content
- **Multiple Interfaces**: Choose between Streamlit web app or FastAPI backend
- **Smart Thresholding**: Dynamic threshold calculation based on video duration
- **Automatic Organization**: Videos are automatically sorted into approved/rejected folders
- **Resource Monitoring**: Track system performance during processing
- **Concurrent Processing**: Handle multiple videos simultaneously for improved efficiency
- **GPU Acceleration**: Leverage CUDA for faster processing when available

## 🧠 AI Model

The system uses a fine-tuned YOLO model (`640m.pt`) trained to detect various explicit content categories:

- `BELLY_EXPOSED`
- `ARMPITS_EXPOSED`
- `FEMALE_BREAST_EXPOSED`
- `FEMALE_GENITALIA_EXPOSED`
- `MALE_GENITALIA_EXPOSED`
- `BUTTOCKS_EXPOSED`
- `ANUS_EXPOSED`
- `MALE_BREAST_EXPOSED`

## 📁 Project Structure

```
vidmoderation/
├── app.py                 # Basic Streamlit application
├── new.py                 # Enhanced Streamlit app with resource monitoring
├── main.py                # FastAPI backend service
├── requirements.txt       # Python dependencies
├── 640m.pt               # YOLO model weights
├── uploaded_videos/       # Approved videos storage
├── discarded_videos/      # Rejected videos storage
└── README.md             # This file
```

## 🛠️ Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd vidmoderation
   ```

2. **Create a virtual environment**
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

4. **Ensure model file is present**
   - Make sure `640m.pt` is in the project root directory
   - If not available, you'll need to provide your own trained YOLO model

## 🚀 Usage

### Option 1: Basic Streamlit App
```bash
streamlit run app.py
```

### Option 2: Enhanced Streamlit App (with monitoring)
```bash
streamlit run new.py
```

### Option 3: FastAPI Backend
```bash
uvicorn main:app --reload --host 0.0.0.0 --port 8000
```

## 📊 How It Works

1. **Video Upload**: Users upload video files through the web interface
2. **Frame Analysis**: The system processes each frame using the YOLO model
3. **Content Detection**: AI identifies explicit content categories in frames
4. **Threshold Evaluation**: 
   - Videos > 60s: 0.5% of frames must contain explicit content
   - Videos ≤ 60s: 8% of frames must contain explicit content
5. **Decision Making**: Videos exceeding thresholds are automatically rejected
6. **Organization**: Files are moved to appropriate folders based on results

## 🔧 Configuration

### Threshold Adjustment
Modify thresholds in the code:
```python
# In process_video function
threshold_percent = 0.005 if duration > 60 else 0.08
```

### Adding New Labels
Update the `explicit_labels` list:
```python
explicit_labels = [
    "YOUR_NEW_LABEL",
    # ... existing labels
]
```

### Resource Limits
Adjust concurrent processing:
```python
MAX_CONCURRENT_VIDEOS = 4  # Change as needed
```

## 📋 Requirements

- Python 3.8+
- OpenCV
- PyTorch
- Ultralytics YOLO
- Streamlit (for web interface)
- FastAPI (for API service)
- CUDA-compatible GPU (optional, for acceleration)

## 🔍 API Endpoints (FastAPI)

### POST `/analyze`
Analyze a video file for explicit content.

**Request:**
- File upload (multipart/form-data)

**Response:**
```json
{
  "filename": "video.mp4",
  "is_safe": false,
  "explicit_counts": {
    "FEMALE_BREAST_EXPOSED": 15
  },
  "threshold": 10,
  "problematic_labels": ["FEMALE_BREAST_EXPOSED"]
}
```

## 🎛️ System Monitoring

The enhanced Streamlit app (`new.py`) provides real-time monitoring:
- CPU usage percentage
- Memory consumption
- Active threads count
- Processing status

## ⚠️ Important Notes

- Ensure you have proper rights/permissions to use the YOLO model
- Videos are permanently moved to respective folders after processing
- Large videos may take significant time to process
- GPU acceleration significantly improves processing speed

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.

## 🛡️ Disclaimer

This tool is designed for content moderation purposes. Always ensure compliance with local laws and platform guidelines when implementing content moderation systems. The accuracy of AI-based content detection may vary, and human review may be necessary for critical applications.

## 📞 Support

For questions, issues, or contributions, please open an issue on GitHub or contact the development team.

---

**Built with ❤️ for safer digital spaces**