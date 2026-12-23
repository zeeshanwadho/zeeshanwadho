name: GitHub-Profile-3D-Contrib

on:
  schedule:
    - cron: "0 19 * * *"   # roz raat 12 baje (Pakistan)
  workflow_dispatch:

permissions:
  contents: write

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: yoshi389111/github-profile-3d-contrib@latest
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
          USERNAME: ${{ github.repository_owner }}
      - name: Commit and push
        run: |
          git config user.name "github-actions[bot]"
          git config user.email "41898282+github-actions[bot]@users.noreply.github.com"
          git add -A profile-3d-contrib
          git diff --cached --quiet || git commit -m "Update 3D contribution graph"
          git push
<div align="center">

<img width="100%" src="./assets/banner.svg" alt="Zeeshan Ali - Cybersecurity, Python, Linux"/>

<a href="https://linkedin.com/in/zeeshan-wadho"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
<a href="mailto:zeeshanwadho.szabist@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/></a>

</div>

## 👨‍💻 About Me

I'm a BS Computer Science student focused on **defensive cybersecurity**. I build practical projects with Python and Linux, and I'm learning networking, web security and AI.

## 🧰 Tech Stack

<p align="center">
<img src="https://skillicons.dev/icons?i=python,java,cpp,js,html,css,bash,mysql,flask,linux,ubuntu,kali,git,github,vscode&perline=8" alt="Tech stack"/>
</p>

## 🚀 Featured Projects

| Project | What it does | Built with |
|---|---|---|
| 🛡️ [Linux System Health Monitor](https://github.com/zeeshanwadho/Linux-System-Health-Monitor) | CPU, memory, disk and process reports for Ubuntu | Bash |
| 📦 [Smart Inventory Pro AI](https://github.com/zeeshanwadho/Smart_Inventory_Pro_AI) | Inventory dashboard with an AI chat assistant | Python, Streamlit, SQLite |
| 🤖 [NOVA AI](https://github.com/zeeshanwadho/NOVA-AI-Personal-Assistant) | Personal assistant with tasks, chat and document summaries | Flask, MySQL, OpenAI API |
| 🎮 [GameVerse](https://github.com/zeeshanwadho/gameverse) | Six browser games with accounts and leaderboards | Flask, MySQL, JavaScript |
| 🍔 [Burger District](https://github.com/zeeshanwadho/burger-district) | Animated food ordering website with cart | HTML, CSS, JavaScript |

## 📊 3D Contribution Graph

<div align="center">

<img width="100%" src="./profile-3d-contrib/profile-night-view.svg" alt="3D contribution graph"/>

</div>

## 🎯 Current Mission

```text
> Learning defensive cybersecurity
> Practicing Linux and networking
> Building an open-source portfolio
```

<div align="center">

**THINK SECURE. BUILD SMART. KEEP LEARNING.**

</div>
