<p align="center"><img src=".github/readme/banner.webp" width="100%" alt="Sound Classifier: Clap, and the screen changes"></p>

A web app that **listens through your microphone** and recognises sounds in real time, like a clap, using a custom audio model trained with Google Teachable Machine.

Built while learning during the **Moonlight Machine Learning Workshop** (trainer: Naveen).

<p align="center"><picture><source media="(max-width: 600px)" srcset=".github/readme/short-phone.webp"><img src=".github/readme/short.webp" width="100%" alt="Can a web page react to a clap? I trained the sound model with Teachable Machine. Listens through the microphone, live in the browser. A clap switches the screen between light and dark."></picture></p>

<h3><picture><source media="(max-width: 600px)" srcset=".github/readme/title-1-phone.webp"><img src=".github/readme/title-1.webp" width="100%" alt="Demo"></picture></h3>

Watch **`Audio Project.mp4`** in this repo to see it running live.

<h3><picture><source media="(max-width: 600px)" srcset=".github/readme/title-2-phone.webp"><img src=".github/readme/title-2.webp" width="100%" alt="How it works"></picture></h3>

The microphone input is classified continuously by a Teachable Machine sound model. When it hears a **clap**, the screen switches state (light/dark), and the current sound and confidence are displayed.

<h3><picture><source media="(max-width: 600px)" srcset=".github/readme/title-3-phone.webp"><img src=".github/readme/title-3.webp" width="100%" alt="Tech Stack"></picture></h3>

[Google Teachable Machine](https://teachablemachine.withgoogle.com/) (model training) · [ml5.js](https://ml5js.org/) (`soundClassifier`) · [p5.js](https://p5js.org/) (canvas, webcam, sound) · JavaScript

<h3><picture><source media="(max-width: 600px)" srcset=".github/readme/title-4-phone.webp"><img src=".github/readme/title-4.webp" width="100%" alt="What I learned"></picture></h3>

- Training a custom ML model without code using Teachable Machine
- Loading a trained model in the browser and running predictions in real time
- Turning predictions into interactive output (visuals and sound)

<h3><picture><source media="(max-width: 600px)" srcset=".github/readme/title-5-phone.webp"><img src=".github/readme/title-5.webp" width="100%" alt="For developers"></picture></h3>

<details>
<summary><b>Run it</b></summary>

1. Download or clone this repo
2. Serve the folder with any local server (browsers block webcam/mic on plain files), for example:
   ```bash
   python -m http.server 8000
   ```
3. Open **http://localhost:8000** and allow camera/microphone access
4. Click once on the page to enable sound

Or publish it free with **GitHub Pages**: *Settings → Pages → Deploy from branch → `main`*.

</details>

---

<p align="center">
  <a href="https://github.com/Amulpappu"><img src=".github/readme/more.webp" width="290" alt="More projects by Lohith"></a>
  <a href="https://lohith-portfolio-ten.vercel.app"><img src=".github/readme/portfolio.webp" width="290" alt="See my portfolio"></a>
</p>

<p align="center">Built by <b>Lohith K</b>, B.E. CSE (Cyber Security) student at Rathinam Technical Campus. <a href="https://www.linkedin.com/in/lohith-k-b1331a3a8">LinkedIn</a></p>
