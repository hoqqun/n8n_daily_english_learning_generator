\# 🎯 n8n Daily English Learning Generator



An automated n8n workflow that generates personalized English learning materials daily using Claude AI and OpenAI TTS.



!\[n8n](https://img.shields.io/badge/n8n-workflow-orange)

!\[Claude](https://img.shields.io/badge/Claude-AI-blueviolet)

!\[OpenAI](https://img.shields.io/badge/OpenAI-TTS-green)

!\[License](https://img.shields.io/badge/license-MIT-blue)



\## ✨ Features



\- \*\*Daily Automated Generation\*\* - Runs on schedule to create fresh learning materials every day

\- \*\*AI-Powered Content\*\* - Uses Claude to generate contextually relevant phrases and dialogues

\- \*\*Text-to-Speech Audio\*\* - OpenAI TTS generates native pronunciation for all content

\- \*\*Interactive HTML Interface\*\* - Clean, mobile-friendly UI with tap-to-reveal answers

\- \*\*Spaced Repetition Support\*\* - Tracks difficult expressions for review in future sessions

\- \*\*Feedback Loop\*\* - Your comments influence the next day's material generation



\## 🔄 How It Works



```

┌─────────────┐     ┌─────────────┐     ┌─────────────┐

│  Schedule   │────▶│ Read Log    │────▶│ Claude AI   │

│  Trigger    │     │ (History)   │     │ (Generate)  │

└─────────────┘     └─────────────┘     └─────────────┘

&nbsp;                                              │

&nbsp;                                              ▼

┌─────────────┐     ┌─────────────┐     ┌─────────────┐

│  Save HTML  │◀────│ OpenAI TTS  │◀────│ Parse JSON  │

│  + Audio    │     │ (Audio)     │     │ Material    │

└─────────────┘     └─────────────┘     └─────────────┘

&nbsp;                                              │

&nbsp;                                              ▼

&nbsp;                                       ┌─────────────┐

&nbsp;                                       │ Update Log  │

&nbsp;                                       │ (Feedback)  │

&nbsp;                                       └─────────────┘

```



1\. \*\*Trigger\*\* - Workflow runs daily at your configured time

2\. \*\*Load History\*\* - Reads previous difficult expressions and user comments

3\. \*\*Generate Content\*\* - Claude creates personalized phrases and dialogues

4\. \*\*Create Audio\*\* - OpenAI TTS generates MP3 files for each sentence

5\. \*\*Build Interface\*\* - Generates an interactive HTML page

6\. \*\*Save Feedback\*\* - Updates the learning log for continuous improvement



\## 📋 Prerequisites



\- \[n8n](https://n8n.io/) (self-hosted or cloud)

\- \[Anthropic API key](https://console.anthropic.com/) (for Claude)

\- \[OpenAI API key](https://platform.openai.com/) (for TTS)

\- File system access (for saving generated materials)



\## 🚀 Setup



\### 1. Import the Workflow



1\. Download `daily-english-learning-workflow.json`

2\. In n8n, go to \*\*Workflows\*\* → \*\*Import from File\*\*

3\. Select the downloaded JSON file



\### 2. Configure Credentials



\*\*Anthropic (Claude):\*\*

1\. Go to \*\*Credentials\*\* → \*\*Add Credential\*\* → \*\*Anthropic\*\*

2\. Enter your Anthropic API key

3\. Update the "Anthropic Chat Model" node to use this credential



\*\*OpenAI (TTS):\*\*

1\. Go to \*\*Credentials\*\* → \*\*Add Credential\*\* → \*\*HTTP Bearer Auth\*\*

2\. Enter your OpenAI API key as the Bearer token

3\. Update the "OpenAI TTS" node to use this credential



\### 3. Configure File Paths



Update these paths in the workflow to match your setup:



| Node | Parameter | Description |

|------|-----------|-------------|

| Read Study Log | `fileSelector` | Path to `learning\_log.json` |

| Parse Material | `outputDir` | Output directory for generated files |

| Save Updated Log | `fileName` | Path to save updated log |



Example paths:

```

/data/english-learning/learning\_log.json

/data/english-learning/output/

```



\### 4. Customize the Prompt (Optional)



Edit the "AI Agent" node to customize:

\- Your profession/industry for relevant vocabulary

\- Target scenarios (conferences, meetings, etc.)

\- Preferred difficulty level



\### 5. Set Your Schedule



Edit the "Daily Schedule" node to set when materials are generated.



\### 6. Activate \& Run



1\. Click \*\*Save\*\*

2\. Toggle the workflow to \*\*Active\*\*

3\. Or click \*\*Execute Workflow\*\* to test immediately



\## 📁 Output Structure



```

output/

└── 2025-01-02/

&nbsp;   ├── index.html          # Interactive learning page

&nbsp;   └── audio/

&nbsp;       ├── sentence\_01.mp3 # Individual phrase audio

&nbsp;       ├── sentence\_02.mp3

&nbsp;       ├── sentence\_03.mp3

&nbsp;       └── dialogue.mp3    # Full dialogue audio

```



\## 🎨 Customization



\### Change the AI Model



In the "Anthropic Chat Model" node, you can switch between:

\- `claude-sonnet-4-20250514` (recommended, cost-effective)

\- `claude-opus-4-5-20251101` (highest quality)



\### Change the TTS Voice



In the "OpenAI TTS" node, modify the `voice` parameter:

\- `alloy` (default, neutral)

\- `echo` (male)

\- `fable` (British)

\- `onyx` (deep male)

\- `nova` (female)

\- `shimmer` (soft female)



\### Add Webhook Feedback



Uncomment the webhook section in the generated HTML to send feedback back to n8n for a complete learning loop.



\## 📄 License



MIT License - feel free to use, modify, and distribute.



---



\*\*Built with:\*\*

\- \[n8n](https://n8n.io/) - Workflow automation

\- \[Claude](https://www.anthropic.com/claude) - AI content generation

\- \[OpenAI TTS](https://platform.openai.com/docs/guides/text-to-speech) - Text-to-speech

