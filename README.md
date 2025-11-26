# Real-Time Gym Companion

This project builds a real-time gym companion and fitness form coach using Vision Agents.

The agent uses video processing to watch your workout movements, count reps, and provide instant voice feedback to improve your form.

## Prerequisites

- Python 3.13 or higher
- API keys for:
  - Gemini (for real-time LLM with vision)
  - Stream (for video/audio infrastructure)
  - Alternatively: OpenAI (if using OpenAI Realtime instead)

## Installation

1. Install dependencies using uv:
   ```bash
   uv sync
   ```

2. Create a `.env` file with your API keys:
   ```
   GEMINI_API_KEY=your_gemini_key
   STREAM_API_KEY=your_stream_key
   STREAM_API_SECRET=your_stream_secret
   ```

   If using OpenAI instead of Gemini, also add:
   ```
   OPENAI_API_KEY=your_openai_key
   ```

## Running the App

Run the agent:
```bash
uv run gym_buddy.py
```

The agent will:
1. Create a video call
2. Open a demo UI in your browser
3. Join the call and start watching
4. Ask you to do a squat exercise
5. Analyze your moves, positions and provide feedback

## How It Works

1. Video Capture: The user's camera feeds video to the agent
2. Pose Detection: YOLO analyzes each frame and extracts body position data
3. LLM Processing: The realtime LLM receives both the video and pose data
4. Analysis: The LLM watches the workout and evaluates technique
5. Feedback: The agent speaks feedback based on coaching guidelines

## Learn More

- [Vision Agents Documentation](https://visionagents.ai/introduction)
- [Stream Video SDK](https://getstream.io/video/)
- [YOLO Pose Detection](https://www.ultralytics.com/yolo)



```bash
python -m uv pip install vision-agents vision-agents-plugins-getstream vision-agents-plugins-gemini vision-agents-plugins-ultralytics python-dotenv
```