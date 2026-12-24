<p align="center">
  <img src="assets/hero.svg" alt="VisionMate AI" width="100%"/>
</p>

<p align="center">
  <b>VisionMate AI</b> is an interactive computer vision application built with Python, Streamlit and Google's Gemini AI.<br/>
  Upload an image or capture one with your camera, and get AI-generated visual insights in natural language.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python"/>
  <img src="https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white" alt="Streamlit"/>
  <img src="https://img.shields.io/badge/Google%20Gemini-8E75B2?style=for-the-badge&logo=googlegemini&logoColor=white" alt="Gemini"/>
  <img src="https://img.shields.io/badge/Status-Under%20Development-f59e0b?style=for-the-badge" alt="Status"/>
</p>

---

## ✨ What it can do

<table>
  <tr>
    <td width="33%" valign="top">🖼️ <b>Image Upload</b><br/>Upload images for AI analysis</td>
    <td width="33%" valign="top">📸 <b>Camera Input</b><br/>Capture images straight from your camera</td>
    <td width="33%" valign="top">🤖 <b>AI-Powered Analysis</b><br/>Understand image content using Gemini AI</td>
  </tr>
  <tr>
    <td valign="top">🔍 <b>Visual Understanding</b><br/>Extract meaningful information from images</td>
    <td valign="top">💬 <b>Natural Language Insights</b><br/>Get easy-to-understand AI responses</td>
    <td valign="top">📥 <b>Download Results</b><br/>Save the generated analysis</td>
  </tr>
</table>

<p align="center">🎨 <b>Interactive UI</b> · Clean, responsive and user-friendly</p>

---

## 🧠 Project Mind Map

<p align="center">
  <img src="assets/mindmap.svg" alt="VisionMate AI mind map" width="100%"/>
</p>

<details>
<summary><b>🗺️ Original Mermaid mind map</b></summary>

```mermaid
mindmap
  root((VisionMate AI))
    Frontend
      Streamlit
      Custom UI
      Sidebar
      Image Gallery
      Camera Input
    Image Processing
      Image Upload
      PIL
      Image Conversion
    AI Engine
      Google Gemini API
      Image Understanding
      Prompt Engineering
      AI Response
    Output
      Visual Insights
      Natural Language Results
      Download Analysis
    Security
      API Key
      Secrets Management
    Development
      Python
      VS Code
      Git
      GitHub
```

</details>

## 🔄 Project Workflow

<p align="center">
  <img src="assets/workflow.svg" alt="VisionMate AI workflow" width="100%"/>
</p>

<details>
<summary><b>🗺️ Original Mermaid flowchart</b></summary>

```mermaid
flowchart TD
    A[Start VisionMate AI] --> B[Upload or Capture Image]
    B --> C[Image Processing]
    C --> D[Select Analysis Task]
    D --> E[Send Image and Prompt to Gemini AI]
    E --> F[AI Analyzes Image]
    F --> G[Display Visual Insights]
    G --> H[Download Analysis]
```

</details>

---

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| 🐍 Python | Core programming |
| 🖥️ Streamlit | Web application |
| ✨ Google Gemini API | AI image understanding |
| 🖼️ Pillow (PIL) | Image processing |
| 🌱 Git & GitHub | Version control |

## 🚀 Installation & Setup

```bash
# 1. Clone the repository
git clone https://github.com/21vicky/VisionMate-AI.git

# 2. Open the project folder
cd VisionMate-AI

# 3. Create a virtual environment
python -m venv venv

# 4. Activate the environment (Windows)
venv\Scripts\activate

# 5. Install dependencies
pip install -r requirements.txt
```

**6. Configure your Gemini API key**

Create `.streamlit/secrets.toml` and add:

```toml
GEMINI_API_KEY = "YOUR_GEMINI_API_KEY"
```

> [!CAUTION]
> Never upload your API key to GitHub. `secrets.toml` is kept locally and excluded from the repository.

**7. Run the application**

```bash
streamlit run app.py
```

## 📁 Project Structure

<details>
<summary><b>Click to expand</b></summary>

```text
VisionMate-AI/
│
├── app.py
├── requirements.txt
├── README.md
├── ROADMAP.md
├── DAILY_PROGRESS.md
│
├── assets/                 # README banner, mind map and workflow animation
│
├── .streamlit/
│   └── secrets.toml        # local only, excluded from GitHub
│
└── .gitignore
```

</details>

---

## 🎯 Project Objective

To explore practical applications of Artificial Intelligence and Computer Vision by building an interactive image-understanding platform using modern AI technologies.

## 📌 Project Status

**Under Development** 🚧

**Upcoming improvements**

- [ ] More image-analysis capabilities
- [ ] Improved AI response handling
- [ ] Better error handling
- [ ] Additional visual intelligence features

---

## 👨‍💻 Developer

<table>
  <tr>
    <td>
      <b>Vignesh U</b><br/>
      <sub>Built with curiosity, Python and AI 🚀</sub><br/><br/>
      <a href="https://github.com/21vicky"><img src="https://img.shields.io/badge/GitHub-21vicky-181717?style=flat-square&logo=github"/></a>
      <a href="https://github.com/21vicky/VisionMate-AI"><img src="https://img.shields.io/badge/Repo-VisionMate--AI-8E75B2?style=flat-square&logo=github"/></a>
      <a href="https://linkedin.com/in/vignesh1121"><img src="https://img.shields.io/badge/LinkedIn-vignesh1121-0A66C2?style=flat-square&logo=linkedin&logoColor=white"/></a>
    </td>
  </tr>
</table>

<p align="center"><sub>⭐ If you find this project interesting, consider giving the repository a star!</sub></p>
