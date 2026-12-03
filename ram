import os, zipfile, textwrap

base = "/mnt/data/github_profile_enhanced"
os.makedirs(base, exist_ok=True)
os.makedirs(os.path.join(base, ".github", "workflows"), exist_ok=True)

readme = r'''<h1 align="center">Hi 👋, I'm Ram Mohan</h1>
<h3 align="center">Aspiring AI/ML Engineer | Data Science Enthusiast | Creative Technologist</h3>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=22&pause=1000&color=36BCF7&center=true&vCenter=true&width=650&lines=Building+Intelligent+Solutions;Exploring+Machine+Learning+%26+LLMs;Transforming+Ideas+into+AI+Projects;Exploring+3D+Animation+%26+Creative+Technology" alt="Animated typing introduction" />
</p>

---

### 🚀 About Me

- 🎓 Aspiring AI/DS Engineer.
- 🤖 Interested in Artificial Intelligence, Machine Learning and Deep Learning.
- 🧠 Exploring LLMs, RAG architectures and Semantic Search.
- 📊 Passionate about Data Science and intelligent data-driven solutions.
- 🎨 Exploring 3D Animation, Blender and procedural design.
- 💻 Building projects that combine AI, technology and creativity.
- 🌱 Continuously learning and improving my technical skills.

### 🛠️ Technical Skills

**Programming & Data Science**
- Python · SQL · NumPy · Pandas · Matplotlib

**AI & Machine Learning**
- Machine Learning · Deep Learning · NLP · LLMs · RAG
- Sentence Transformers · XGBoost

**Tools & Technologies**
- Git & GitHub · VS Code · Streamlit · FAISS · Jupyter Notebook

**Creative Technology**
- Blender · 3D Modelling · 3D Animation
- Procedural Workflows · Visual Storytelling

### 🚀 Featured Projects

| Project | Description | Technologies |
|---|---|---|
| **BioTune** | Semantic retrieval engine for NEET Biology learning | Python, FAISS, MiniLM, Streamlit |
| **ResearchMind AI** | AI-powered research companion | LLMs, RAG, Python |
| **AI Projects** | Intelligent applications and automation experiments | Python, ML, NLP |

### 📊 GitHub Statistics

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=YOUR_USERNAME&show_icons=true&theme=tokyonight&hide_border=true" height="165" alt="GitHub statistics" />
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=YOUR_USERNAME&layout=compact&theme=tokyonight&hide_border=true" height="165" alt="Most used languages" />
</p>

<p align="center">
  <img src="https://streak-stats.demolab.com?user=YOUR_USERNAME&theme=tokyonight&hide_border=true" alt="GitHub contribution streak" />
</p>

### 🐍 Contribution Activity

<p align="center">
  <img src="https://raw.githubusercontent.com/YOUR_USERNAME/YOUR_USERNAME/output/github-contribution-grid-snake-dark.svg" alt="Contribution Snake Animation" />
</p>

### 🎯 Current Focus

- Strengthening Machine Learning fundamentals.
- Exploring advanced ML algorithms such as XGBoost.
- Building LLM-powered applications.
- Improving Data Structures and Algorithms.
- Exploring 3D animation and creative AI workflows.

### 🤝 Connect With Me

<p align="center">
  <a href="https://github.com/YOUR_USERNAME">
    <img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub" />
  </a>
  <a href="https://www.linkedin.com/in/YOUR_LINKEDIN_USERNAME/">
    <img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" />
  </a>
</p>

---

<p align="center"><i>"Building intelligence through code, creativity and continuous learning."</i></p>
'''
with open(os.path.join(base, "README.md"), "w", encoding="utf-8") as f:
    f.write(readme)

snake = r'''name: Generate contribution snake

on:
  schedule:
    - cron: "0 0 * * *"
  workflow_dispatch:

permissions:
  contents: write

jobs:
  generate:
    runs-on: ubuntu-latest
    steps:
      - name: Generate snake animation
        uses: Platane/snk@v3
        with:
          github_user_name: ${{ github.repository_owner }}
          outputs: |
            dist/github-contribution-grid-snake.svg
            dist/github-contribution-grid-snake-dark.svg?palette=github-dark

      - name: Publish to output branch
        uses: crazy-max/ghaction-github-pages@v4
        with:
          target_branch: output
          build_dir: dist
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
'''
with open(os.path.join(base, ".github", "workflows", "snake.yml"), "w", encoding="utf-8") as f:
    f.write(snake)

guide = """# Enhanced GitHub Profile

## Setup
1. Create a **public** GitHub repository whose name exactly matches your GitHub username.
2. Upload `README.md` and the `.github/workflows/snake.yml` workflow from this ZIP.
3. Replace every `YOUR_USERNAME` in `README.md` with your GitHub username.
4. Replace `YOUR_LINKEDIN_USERNAME` with your LinkedIn profile username, or remove the LinkedIn badge if you do not want to show it.
5. Open the repository's **Actions** tab, enable GitHub Actions if prompted, and run **Generate contribution snake** once using **Run workflow**.
6. The workflow publishes the snake animation to the `output` branch. It will then update daily.

## Files
- `README.md` — profile layout, animated header, skills, projects, statistics and links.
- `.github/workflows/snake.yml` — generates and publishes the contribution snake animation.

## Notes
- GitHub statistics cards are provided by third-party services and may occasionally be unavailable or rate-limited.
- The contribution snake appears after the workflow successfully completes.
"""
with open(os.path.join(base, "SETUP.md"), "w", encoding="utf-8") as f:
    f.write(guide)

zip_path = "/mnt/data/github_profile_enhanced.zip"
with zipfile.ZipFile(zip_path, "w", zipfile.ZIP_DEFLATED) as z:
    for root, dirs, files in os.walk(base):
        for name in files:
            full = os.path.join(root, name)
            arc = os.path.relpath(full, base)
            z.write(full, arc)

print(zip_path)
