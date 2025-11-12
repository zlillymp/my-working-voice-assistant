# 🚀 JARVIS - Upgraded Voice Agent

An advanced AI voice assistant with code execution capabilities, powered by:
- **Google Gemini 2.5** (native audio streaming)
- **Open Interpreter** (code execution)
- **LiveKit** (real-time communication infrastructure)

## ⚡ Quick Start

### Run the Agent

```bash
# Activate the virtual environment
source venv/bin/activate

# Start the agent in development mode
python my_agent.py dev
```

This will:
1. Start a local LiveKit server
2. Open a web interface in your browser
3. Allow you to talk to JARVIS with voice

## 🎯 What Makes This Different

### Old JARVIS (jarvis_standalone.py):
- Whisper → GPT-4 → ElevenLabs pipeline
- Higher latency (3 separate API calls)
- Web-only interface via Gradio

### New JARVIS (my_agent.py):
- **Gemini native audio** - single model handles voice in/out
- **Much lower latency** - real-time streaming
- **Professional infrastructure** - LiveKit handles the heavy lifting
- **Code execution** - Open Interpreter tool for running code
- **Production-ready** - can scale to multiple users

## 🛠️ Features

JARVIS can:
- ✅ Execute Python code
- ✅ Run system commands
- ✅ Create/read/modify files
- ✅ Analyze data
- ✅ Search and process information
- ✅ Respond with natural voice (Gemini's "Zephyr" voice)

## 📝 Example Commands

Try saying:
- "What's 2 to the power of 100?"
- "Create a file called hello.txt with the text 'Hello JARVIS'"
- "What files are in my current directory?"
- "Calculate the fibonacci sequence up to 10 numbers"

## 🔧 Configuration

API keys are loaded from environment variables in your `.zshrc`:
- `OPENAI_API_KEY` - for Open Interpreter
- `ELEVENLABS_API_KEY` - not needed for this version (Gemini handles audio)

## 🎨 Customization

Edit `my_agent.py` to customize:
- Voice: Change `voice="Zephyr"` to other Gemini voices
- Temperature: Adjust `temperature=0.8` for creativity (0.0-1.0)
- Instructions: Modify the `instructions` parameter
- Add more tools: Create additional `@llm.ai_callable()` functions

## 🆚 Which Version to Use?

**Use `my_agent.py` (upgraded) if:**
- You want the fastest, lowest latency experience
- You need production-ready infrastructure
- You prefer native audio handling

**Use `jarvis_standalone.py` (Gradio) if:**
- You prefer a simple web interface
- You want to use ElevenLabs voices specifically
- You're more comfortable with the original setup

## 🔍 Troubleshooting

If you encounter issues:

1. **Check imports**: `python test_agent.py`
2. **Verify API keys**: `env | grep OPENAI_API_KEY`
3. **Check logs**: The agent will show errors in the terminal

## 📚 Learn More

- [LiveKit Agents Documentation](https://docs.livekit.io/agents/)
- [Google Gemini API](https://ai.google.dev/gemini-api)
- [Open Interpreter Docs](https://docs.openinterpreter.com/)

