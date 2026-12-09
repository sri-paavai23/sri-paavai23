<!-- ═══════════════════════════════ BANNER ═══════════════════════════════ -->
<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="[BANNER_DARK_URL]">
    <source media="(prefers-color-scheme: light)" srcset="[BANNER_LIGHT_URL]">
    <img alt="[YOUR_NAME] banner" src="[BANNER_LIGHT_URL]" width="100%">
  </picture>
</div>

<br>

<!-- ═══════════════════════════════ TITLE ═══════════════════════════════ -->
<h1 align="center">
  Hey there, I'm [SRINIVASAN V] <img src="https://raw.githubusercontent.com/MartinHeinz/MartinHeinz/master/wave.gif" width="30px" alt="wave">
</h1>

<!-- ═══════════════════════════ TYPING ANIMATION ═══════════════════════════ -->
<div align="center">
  <a href="https://git.io/typing-svg">
    <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&duration=3000&pause=1000&color=EF93C4&center=true&vCenter=true&width=600&lines=[TYPING_LINE_1];[TYPING_LINE_2];[TYPING_LINE_3];[TYPING_LINE_4]" alt="Typing SVG" />
  </a>
</div>

<br>

<!-- ═══════════════════════════════ BADGES ═══════════════════════════════ -->
<div align="center">
  <a href="https://github.com/[YOUR_USERNAME]?tab=followers">
    <img src="https://img.shields.io/github/followers/[YOUR_USERNAME]?style=for-the-badge&logo=github&logoColor=white&label=Followers&labelColor=1a1a2e&color=EF93C4" alt="Followers" />
  </a>
  &nbsp;
  <a href="https://github.com/[YOUR_USERNAME]?tab=repositories">
    <img src="https://img.shields.io/github/stars/[YOUR_USERNAME]?style=for-the-badge&logo=github&logoColor=white&label=Stars&labelColor=1a1a2e&color=F8BBD0" alt="Stars" />
  </a>
  &nbsp;
  <img src="https://komarev.com/ghpvc/?username=[YOUR_USERNAME]&style=for-the-badge&label=Profile+Views&labelColor=1a1a2e&color=FF69B4" alt="Profile Views" />
</div>

<br>

<!-- ═══════════════════════════════ ABOUT ME ═══════════════════════════════ -->
<h2 align="center">✨ About Me ✨</h2>

<table align="center" width="100%">
  <tr>
    <td width="65%" valign="middle">
      <p>👋 Hi! I'm <b>[YOUR_NAME]</b>, a <b>[YOUR_ROLE]</b> based in <b>[YOUR_LOCATION]</b>.</p>
      <p>🔭 I'm currently working on <b>[CURRENT_PROJECT]</b></p>
      <p>🌱 I'm currently learning <b>[CURRENTLY_LEARNING]</b></p>
      <p>🤝 I'm looking to collaborate on <b>[COLLABORATION_INTERESTS]</b></p>
      <p>💬 Ask me about <b>[TOPICS_TO_ASK_ABOUT]</b></p>
      <p>⚡ Fun fact: <b>[FUN_FACT]</b></p>
    </td>
    <td width="35%" align="center" valign="middle">
      <img src="[ABOUT_IMAGE_URL]" alt="[YOUR_NAME]" width="100%" style="border-radius: 20px;" />
    </td>
  </tr>
</table>

<br>

<!-- ═══════════════════════════════ TECH STACK ═══════════════════════════════ -->
<h2 align="center">🛠️ Tech Stack 🛠️</h2>

<div align="center">
  <a href="https://skillicons.dev">
    <img src="https://skillicons.dev/icons?i=[SKILL_ICON_1],[SKILL_ICON_2],[SKILL_ICON_3],[SKILL_ICON_4],[SKILL_ICON_5],[SKILL_ICON_6],[SKILL_ICON_7],[SKILL_ICON_8]&perline=8" alt="Tech Stack" />
  </a>
  <br><br>
  <a href="https://skillicons.dev">
    <img src="https://skillicons.dev/icons?i=[SKILL_ICON_9],[SKILL_ICON_10],[SKILL_ICON_11],[SKILL_ICON_12],[SKILL_ICON_13],[SKILL_ICON_14],[SKILL_ICON_15],[SKILL_ICON_16]&perline=8" alt="Tools" />
  </a>
</div>

<br>

<!-- ═══════════════════════════════ GITHUB STATS ═══════════════════════════════ -->
<h2 align="center">📊 GitHub Stats 📊</h2>

<div align="center">
  <img src="https://github-readme-streak-stats.herokuapp.com/?user=[YOUR_USERNAME]&theme=transparent&hide_border=true&ring=EF93C4&fire=FF69B4&currStreakLabel=EF93C4&currStreakNum=F8BBD0&sideLabels=EF93C4&sideNums=F8BBD0&dates=F8BBD0&background=00000000" alt="GitHub Streak" />
</div>

<br>

<div align="center">
  <img src="https://github-readme-activity-graph.vercel.app/graph?username=[YOUR_USERNAME]&bg_color=00000000&color=F8BBD0&line=EF93C4&point=FF69B4&area=true&area_color=EF93C4&hide_border=true&title_color=FF69B4" alt="Activity Graph" width="100%" />
</div>

<br>

<!-- ═══════════════════════════ CONTRIBUTION SNAKE ═══════════════════════════ -->
<h2 align="center">🐍 Contribution Snake 🐍</h2>

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/[YOUR_USERNAME]/[YOUR_USERNAME]/output/github-snake-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/[YOUR_USERNAME]/[YOUR_USERNAME]/output/github-snake.svg">
    <img alt="Contribution Snake" src="https://raw.githubusercontent.com/[YOUR_USERNAME]/[YOUR_USERNAME]/output/github-snake.svg" width="100%" />
  </picture>
</div>

<!--
═══════════════════════════════════════════════════════════════════════════
  GITHUB ACTION: Contribution Snake
  Create the file: .github/workflows/snake.yml in your [YOUR_USERNAME]/[YOUR_USERNAME] repo

  name: Generate Snake Animation

  on:
    schedule:
      - cron: "0 */12 * * *"
    workflow_dispatch:
    push:
      branches:
        - main

  permissions:
    contents: write

  jobs:
    generate:
      runs-on: ubuntu-latest
      timeout-minutes: 10
      steps:
        - name: Generate snake.svg
          uses: Platane/snk/svg-only@v3
          with:
            github_user_name: ${{ github.repository_owner }}
            outputs: |
              dist/github-snake.svg
              dist/github-snake-dark.svg?palette=github-dark&color_snake=#EF93C4&color_dots=#2d333b,#F8BBD0,#f4a6c8,#FF69B4,#EF93C4

        - name: Push to output branch
          uses: crazy-max/ghaction-github-pages@v3.1.0
          with:
            target_branch: output
            build_dir: dist
          env:
            GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
═══════════════════════════════════════════════════════════════════════════
-->

<br>

<!-- ═══════════════════════════════ CONNECT ═══════════════════════════════ -->
<h2 align="center">🌐 Let's Connect 🌐</h2>

<div align="center">
  <a href="https://linkedin.com/in/[YOUR_LINKEDIN_USERNAME]">
    <img src="https://img.shields.io/badge/LinkedIn-EF93C4?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" />
  </a>
  <a href="https://x.com/[YOUR_X_USERNAME]">
    <img src="https://img.shields.io/badge/X-F8BBD0?style=for-the-badge&logo=x&logoColor=black" alt="X" />
  </a>
  <a href="https://instagram.com/[YOUR_INSTAGRAM_USERNAME]">
    <img src="https://img.shields.io/badge/Instagram-FF69B4?style=for-the-badge&logo=instagram&logoColor=white" alt="Instagram" />
  </a>
  <a href="https://tiktok.com/@[YOUR_TIKTOK_USERNAME]">
    <img src="https://img.shields.io/badge/TikTok-EF93C4?style=for-the-badge&logo=tiktok&logoColor=white" alt="TikTok" />
  </a>
  <a href="https://youtube.com/@[YOUR_YOUTUBE_HANDLE]">
    <img src="https://img.shields.io/badge/YouTube-F8BBD0?style=for-the-badge&logo=youtube&logoColor=black" alt="YouTube" />
  </a>
  <a href="mailto:[YOUR_EMAIL]">
    <img src="https://img.shields.io/badge/Email-FF69B4?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" />
  </a>
</div>

<br>

<!-- ═══════════════════════════════ FOOTER ═══════════════════════════════ -->
<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=12,18,24&height=140&section=footer&text=Thanks%20for%20stopping%20by!&fontSize=22&fontColor=ffffff&fontAlignY=70&animation=twinkling" width="100%" alt="Footer" />
</div>
