<p align="center">
  <img src="banner.svg" alt="Shisht Tiwari: security and ML tools, browser games you can play" width="100%">
</p>

# Hi, I'm Shisht

Final-year IT student at G.L. Bajaj, Greater Noida. I mostly build security and ML tools, and lately a few browser games. I like projects with a link you can click and try, so most of mine have one.

## Things you can actually try

| Project | What it is | Try it |
| --- | --- | --- |
| [Arcade Lab](https://github.com/shisht04/arcade-lab) | Nine browser games, including a 3D endless runner and a 3D stack tower in Three.js | [Play](https://shisht04.github.io/arcade-lab/) |
| [RiskSage](https://github.com/shisht04/RiskSage) | Insider threat detection: an ensemble of Isolation Forest, autoencoder and LSTM, with SHAP explanations and a blast-radius view of what a flagged user touched | [Dashboard](https://risksage.vercel.app) |
| [TacticScope](https://github.com/shisht04/TacticScope) | Football tactical analysis from video: player tracking, team colours, formation estimate. Runs on CPU, no GPU needed | [Live demo](https://tacticscope.streamlit.app/) |
| [TripCraft](https://github.com/shisht04/TripCraft) | AI travel planner that builds day-wise itineraries with stays, food and transit | [Open](https://web-production-c4dbcd8f.up.railway.app/) |

<p align="center">
  <a href="https://shisht04.github.io/arcade-lab/"><img src="game-runner.svg" alt="Neon Rush 3D" width="49%"></a>
  <a href="https://shisht04.github.io/arcade-lab/"><img src="game-stack.svg" alt="Stack Tower 3D" width="49%"></a>
  <a href="https://shisht04.github.io/arcade-lab/"><img src="game-racer.svg" alt="Turbo Racer" width="49%"></a>
  <a href="https://shisht04.github.io/arcade-lab/"><img src="game-dash.svg" alt="Neon Dash" width="49%"></a>
</p>

<p align="center">
  <a href="https://tacticscope.streamlit.app/"><img src="tacticscope.jpg" alt="TacticScope interface" width="72%"></a>
</p>

<details>
<summary><b>Honest notes on the projects above</b></summary>

<br>

- **RiskSage** runs on a synthetic demo dataset in the live dashboard. I am evaluating it separately on the LANL real-world auth logs, and the two are kept fully apart so the numbers never mix. On a chronological holdout of the synthetic data it scores precision 0.852, recall 0.920, F1 0.885.
- **TacticScope** was built for my own laptop (Ryzen 5, no dedicated GPU), so it uses small YOLO models and frame striding. On my 18 second test clip it finds 18 reliable tracks out of 30 detected, and it says so instead of inflating the numbers.
- **Arcade Lab** started as five classic games, got called boring, and grew into nine with two real 3D games. Four small files, no build step, hosted free on GitHub Pages.

</details>

## Also here

- [TrafficShield](https://github.com/shisht04/TrafficShield): network traffic analysis from PCAP files, C++ with a Flask dashboard.
- [network-log-analyzer](https://github.com/shisht04/network-log-analyzer): plain Java program that flags suspicious IPs in web server logs (password guessing, scanning) with a threat score and reasons.

## What I work with

Python, C++, Java, JavaScript. FastAPI, Flask, React and Next.js on the web side. scikit-learn, PyTorch and SHAP for ML. Three.js and Canvas for anything visual. Git, Docker basics, Railway, Vercel and GitHub Pages for shipping.

## Right now

Finishing my two final-year capstones (RiskSage and TripCraft) and looking for software or security roles starting 2027.

Reach me at [shishttiwari00@gmail.com](mailto:shishttiwari00@gmail.com).
