# 🎓 AI-Powered Daily English Learning System for n8n

An automated English learning material generator that creates personalized daily lessons with audio, tracks your progress, and adapts to your feedback.

## 📋 Overview

This system consists of two n8n workflows that work together:

```
┌─────────────────────────────────────────────────────────────────┐
│                    LEARNING FEEDBACK LOOP                        │
│                                                                  │
│  ┌──────────────┐    ┌──────────────┐    ┌──────────────┐       │
│  │ 1. Generate  │───▶│ 2. User      │───▶│ 3. Feedback  │       │
│  │   Material   │    │   Studies    │    │   Receiver   │       │
│  └──────────────┘    └──────────────┘    └──────────────┘       │
│         ▲                                       │                │
│         │                                       │                │
│         └───────────────────────────────────────┘                │
│              Feedback influences next generation                 │
└─────────────────────────────────────────────────────────────────┘
```

### Workflow 1: Daily English Learning Generator
- Runs daily (scheduled)
- Generates personalized English phrases and dialogues using Claude AI
- Creates audio files using OpenAI TTS
- Produces an interactive HTML page for studying
- Incorporates past difficult expressions and user feedback

### Workflow 2: English Learning Feedback Receiver
- Receives feedback via webhook when user submits their review
- Tracks difficult expressions for future review
- Stores learning comments to improve future materials
- Maintains both daily and master logs

## ✨ Features

- **AI-Generated Content**: Uses Claude to create contextually relevant phrases
- **Text-to-Speech**: Native pronunciation audio for all phrases
- **Interactive HTML**: Tap-to-reveal English translations
- **Spaced Repetition**: Difficult expressions are automatically included in future lessons
- **Feedback Loop**: Your comments shape future material generation
- **Customizable**: Easily adapt the prompt for your learning goals

## 📁 File Structure

```
/your/storage/path/english-daily/
├── learning_log.json          # Master log (all feedback history)
└── output/
    └── YYYY-MM-DD/
        ├── index.html         # Daily learning page
        ├── learning_log.json  # Daily feedback
        └── audio/
            ├── sentence_01.mp3
            ├── sentence_02.mp3
            └── dialogue.mp3
```

## 🚀 Setup Instructions

### Prerequisites
- n8n instance (self-hosted or cloud)
- Anthropic API key (for Claude)
- OpenAI API key (for TTS)
- File storage accessible by n8n

### Step 1: Import Workflows
1. In n8n, go to **Workflows** → **Import from File**
2. Import `Daily_English_Learning_Generator.json`
3. Import `English_Learning_Feedback_Receiver.json`

### Step 2: Configure Credentials
1. **Anthropic API**: Create credential with your API key
2. **OpenAI Bearer Auth**: Create HTTP Bearer Auth credential with your OpenAI API key

### Step 3: Update File Paths
Replace all occurrences of `/path/to/your/storage/` with your actual path:
- In **Daily English Learning Generator**:
  - `Read Study Log` node
  - `Parse Material` node (outputDir)
- In **English Learning Feedback Receiver**:
  - `Read Master Log` node
  - `Prepare Logs` node
  - `Save Master Log` node
  - `Format Response` node

### Step 4: Update Webhook URL
In the **Daily English Learning Generator** → **Create HTML** node:
- Find the `fetch()` call in the JavaScript
- Update `http://YOUR_N8N_HOST:5678/webhook/english-feedback` with your n8n URL

### Step 5: Customize the Prompt
In the **AI Agent** node, customize:
- `[YOUR_NAME]` - Your name
- Learner profile details (occupation, English level, learning goals)
- Any specific topics or situations you want to focus on

### Step 6: Configure Schedule
In the **Daily Schedule Trigger** node:
- Set your preferred time for daily generation
- Default is every 24 hours

### Step 7: Activate Workflows
1. Activate **English Learning Feedback Receiver** first
2. Activate **Daily English Learning Generator**

## 🎯 Customization Ideas

### Change Learning Focus
Modify the AI Agent prompt for different scenarios:
- Job interviews
- Technical presentations
- Casual conversation
- Customer service
- Travel situations

### Adjust Difficulty
- Change the English level description in the prompt
- Add/remove example patterns
- Adjust the number of sentences generated

### Different Languages
Adapt the system for other language pairs by:
- Modifying the prompt language
- Changing the TTS voice settings
- Updating the HTML labels

## 📊 How It Works

1. **Daily Generation** (Morning):
   - Reads previous feedback from `learning_log.json`
   - Claude generates new phrases based on your profile + past difficulties
   - OpenAI creates MP3 audio files
   - HTML page is generated with interactive features

2. **Study Session** (Anytime):
   - Open the generated HTML page
   - Practice translating Japanese → English
   - Listen to native pronunciation
   - Check difficult expressions

3. **Feedback Submission**:
   - Select expressions you found difficult
   - Add comments/requests for future lessons
   - Submit → Webhook triggers Feedback Receiver

4. **Next Day**:
   - Generator reads your feedback
   - Includes 1-2 difficult expressions from history
   - Considers your comments for new content

## 🌐 Serving with Caddy (Optional)

I use [Caddy](https://caddyserver.com/) as a reverse proxy to serve the generated HTML files. This makes it easy to access your daily lessons from any device on your network (or externally with proper setup).

### Example Caddyfile

```caddyfile
english.yourdomain.com {
    root * /path/to/your/storage/english-daily/output
    file_server browse
}
```

### For Local Network Only

```caddyfile
:9000 {
    root * /path/to/your/storage/english-daily/output
    file_server browse
}
```

This gives you:
- **Directory browsing**: See all generated dates at `english.yourdomain.com/`
- **Direct access**: Go to `english.yourdomain.com/2025-01-02/` for a specific day
- **Mobile friendly**: Study on your phone during commute

### With Tailscale

If you're using Tailscale, you can combine it with Caddy for secure remote access without exposing ports to the internet.

## 🔧 Troubleshooting

### Workflow doesn't trigger
- Check if the workflow is activated
- Verify the schedule trigger settings
- Check n8n execution logs

### Audio files not generated
- Verify OpenAI API key is correct
- Check API quota/billing
- Look for errors in the OpenAI TTS node

### Feedback not saving
- Ensure Feedback Receiver workflow is active
- Check webhook URL is correct
- Verify file write permissions

### Files not found
- Confirm paths exist and are accessible
- Check n8n has write permissions
- Create the base directory structure manually if needed

## 📝 License

Feel free to use and modify this system for your personal learning!

## 🤝 Contributing

Found a bug or have an improvement? Feel free to share!

---

*Built with n8n, Claude AI, and OpenAI TTS*