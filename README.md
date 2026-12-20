<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/header-light.svg">
  <img alt="Amro Osman — Machine Learning · AI Engineering · MLOps" src="assets/header-light.svg" width="100%">
</picture>

AI engineering student working toward ML engineering. I learn machine learning from the mathematics up, then work on turning that understanding into working code and, eventually, deployed systems.

**Now:** Andrew Ng's Machine Learning Specialization · Mathematics for Machine Learning · Docker basics

---

### About

I'm studying AI and machine learning with the aim of becoming an AI/ML engineer. I try to learn each algorithm at three levels: the intuition, the mathematics, and an implementation. For linear regression, that means knowing how the weight *w* and bias *b* shape the prediction *ŷ = wx + b*, why gradient descent updates them the way it does, and how to write it in Python.

Training a model is only part of the job. I'm also interested in what comes after: packaging, deploying and monitoring models so they keep working outside a notebook. That's what draws me to ML engineering and MLOps, and why I study tools like Docker alongside the theory.

The long-term aim is practical: AI applications that solve real problems.

### Learning path

1. **Python and programming** · `foundations done`  
   Core Python; building problem-solving through practice.
2. **Mathematics for ML** · `in progress`  
   Linear algebra, calculus, probability and statistics.
3. **Machine learning fundamentals** · `in progress`  
   Andrew Ng's Machine Learning Specialization: linear and logistic regression, cost functions, gradient descent, classification, neural networks, model evaluation, feature engineering.
4. **Deep learning** · `next`  
   Building on the neural networks section of the specialization.
5. **Software engineering for ML** · `exploring`  
   Git and GitHub, project structure, documentation.
6. **MLOps and deployment** · `started`  
   Docker basics so far; FastAPI, MLflow, pipelines, CI/CD and monitoring to follow.

### Tools

Levels show where I am today, not where I'd like to be. They'll change as projects are published here.

| Area | Tools | Level |
| :-- | :-- | :-- |
| Language | <img src="assets/icons/python.svg" width="16" height="16" alt="">&nbsp;Python | Foundations |
| Numerical computing and data | <img src="assets/icons/numpy.svg" width="16" height="16" alt="">&nbsp;NumPy &nbsp; <img src="assets/icons/pandas.svg" width="16" height="16" alt="">&nbsp;pandas | Learning |
| Machine learning | <img src="assets/icons/scikitlearn.svg" width="16" height="16" alt="">&nbsp;scikit-learn | Learning |
| Development | <img src="assets/icons/git.svg" width="16" height="16" alt="">&nbsp;Git &nbsp; <img src="assets/icons/github.svg" width="16" height="16" alt="">&nbsp;GitHub | Learning |
| Containers | <img src="assets/icons/docker.svg" width="16" height="16" alt="">&nbsp;Docker | Started |
| Serving and MLOps | <img src="assets/icons/fastapi.svg" width="16" height="16" alt="">&nbsp;FastAPI &nbsp; <img src="assets/icons/mlflow.svg" width="16" height="16" alt="">&nbsp;MLflow &nbsp; <img src="assets/icons/githubactions.svg" width="16" height="16" alt="">&nbsp;GitHub Actions | Planned |

### Projects

#### [Beyond Words](https://github.com/amro-25/beyond-words)

An eye-gesture communication prototype for hospital patients who can't speak or use their hands. Built for the ATOX × TAMAPUSC Malaysia AI Hackathon 2026.

- **Problem:** patients with speech and motor disabilities need a reliable way to tell nurses what they need.
- **How it works:** MediaPipe Face Landmarker runs on the tablet and detects four deliberate gestures (left, right, up, blink) that select picture tiles in English, Malay, Chinese or Tamil. The request is spoken aloud and sent to paired nurse phones over the ward's local Wi-Fi.
- **Personalisation:** a small scoring model combines time-of-day habits, recent use and hospital routine to start the highlight on the likely tile. This cuts the number of eye movements needed without ever moving tiles or sending anything automatically.
- **Privacy and security:** camera frames never leave the device. The local hub uses single-use pairing codes, hashed session tokens and rate limiting, and is checked by a 28-case attack test script.
- **Stack:** TypeScript, Next.js, React, MediaPipe Tasks Vision (WASM), Tailwind CSS, Python for tests
- **Status:** hackathon prototype

More projects will be added here as they're published.

### How I work

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/philosophy-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/philosophy-light.svg">
  <img alt="Understand → Implement → Experiment → Apply → Deploy → Maintain" src="assets/philosophy-light.svg" width="100%">
</picture>

1. **Understand** the mathematics behind an algorithm before relying on it.
2. **Implement** it from scratch to test that understanding.
3. **Experiment** with real data and measure what actually happens.
4. **Apply** it inside something useful.
5. **Deploy** it so it runs reliably for others.
6. **Maintain** it: monitor, retrain and improve over time.

Right now my work sits in the first two stages.

### Connect

[LinkedIn](https://www.linkedin.com/in/amro-osman-926410425) &nbsp;·&nbsp; [GitHub](https://github.com/amro-25)
