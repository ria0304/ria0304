ĺ<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:6EE7B7,100:3B82F6&height=170&section=header&text=Hi%2C%20I'm%20Ria%20👋&fontSize=44&fontColor=ffffff&fontAlignY=52&animation=twinkling" />

  <a href="https://github.com/ria0304">
    <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=21&pause=1100&color=3B82F6&center=true&vCenter=true&width=640&lines=Full-Stack+%26+ML+Engineer;Research+%7C+GNNs+%7C+Generative+AI+%7C+Computer+Vision;4+Papers+Accepted+%C2%B7+2+Patents+Published;Building+ORVYNE+%26+Lumen+OS;I+build+apps+to+solve+problems+I+actually+have" alt="Typing intro" />
  </a>

### 3rd Year CSE & Data Science @ Manipal University Jaipur

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/ria-s-471902330/)
[![Email](https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:0304rias@gmail.com)
[![Portfolio](https://img.shields.io/badge/Portfolio-000000?style=for-the-badge&logo=vercel&logoColor=white)](https://ria0304.github.io/portfolio/)
[![LeetCode](https://img.shields.io/badge/LeetCode-FFA116?style=for-the-badge&logo=leetcode&logoColor=black)](https://leetcode.com/u/RIA_0304/)

![Papers Accepted](https://img.shields.io/badge/Papers_Accepted-4-2ea44f?style=flat-square)
![Awaiting Decision](https://img.shields.io/badge/Awaiting_Decision-2-8957e5?style=flat-square)
![Patents Published](https://img.shields.io/badge/Patents_Published-2-f0b429?style=flat-square)
![Open to](https://img.shields.io/badge/Seeking-Summer_2027_Internships-3B82F6?style=flat-square)

</div>

---

## 👩‍💻 About Me

```python
ria = {
    "studying":           "CS & Data Science @ MUJ (3rd year, 2024–2028)",
    "currently_building": ["ORVYNE"],
    "shipped":            ["WYA", "Luna"],
    "accepted":           ["WYA @ EDGEI 2026 (Springer LNNS)",
                           "FairFaceGuard @ IMPACT 2026 (Springer ICT)",
                           "HydroDrive-DQN @ MARC 2027 (Springer)",
                           "TryOn @ ComSIA 2027 (Springer LNNS)"],
    "ip":                 ["WYA: patent application published, 4 Dec 2026 (Manipal University Jaipur)",
                           "Greywater: patent application published, 11 Dec 2026 (Manipal University Jaipur)"],
    "interests":          ["Full-Stack Dev", "Machine Learning", "Graph ML",
                           "Generative AI", "Fairness & Causal ML", "Reinforcement Learning", "Research"],
    "stack":              ["Python", "TypeScript", "React", "FastAPI", "PyTorch", "AWS"],
    "looking_for":        "Summer 2027 internships: SWE · ML · Data Science",
    "fun_fact":           "I build apps to solve problems I actually have"
}
```

---

## 🏆 Highlights

| | |
|---|---|
| 📄 **4 papers accepted** | **WYA** at EDGEI 2026 (Springer LNNS, Scopus-indexed, presented)<br>**FairFaceGuard** at IMPACT 2026 (Springer ICT series, presented)<br>**HydroDrive-DQN** at MARC 2027 (Springer, Scopus-indexed)<br>**TryOn** at ComSIA 2027 (Springer LNNS, Scopus-indexed) |
| 📤 **2 papers awaiting decision** | VisualGuard (SANKALP 2027) · Velaris (SOCPROS 2027) |
| 📜 **IP** | WYA patent application published (No. 202611124004 A)<br>Greywater patent application published (No. 202611129556 A)<br>TryOn IDF submitted<brlVelaris patent draft submitted |
| 🚢 **Shipped** | WYA  and Luna built on AWS (EC2 · S3 · CloudFront · SageMaker) with CI/CD and automated tests |

---

## 🚀 Featured Projects

### WYA — What's Your Aesthetic &nbsp; *(Flagship)*

> *Ever felt like your style exists but you just can't name it?*

🏆 **Paper accepted and presented at EDGEI 2026** &nbsp;·&nbsp; 📜 **Patent application published** (No. 202611124004 A, 4 Dec 2026) · Manipal University Jaipur

**WYA** is a full-stack AI wardrobe intelligence platform. Upload garments and a two-tier pipeline (AWS SageMaker FashionCLIP + a local fabric classifier) auto-tags category, colour, fabric and pattern. A Style DNA quiz builds your aesthetic profile, then drives outfit matching, wardrobe gap analysis and sustainability scoring.

🔗 **[View Project →](https://github.com/ria0304/WYA-Whats-Your-Aesthetic)**

```
✦ FastAPI backend on AWS EC2 + CloudFront   ✦ FashionCLIP zero-shot tagging (SageMaker)
✦ JWT auth + rate-limited AI endpoints      ✦ Style DNA engine
✦ Gap analysis with affiliate mapping       ✦ Outfit generation
✦ Sustainability scoring                    ✦ 47 automated tests · GitHub Actions CI/CD
```

> ℹ️ The AWS backend is currently paused for cost management.

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazon-aws&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)

---

### Lumen — A 32-bit x86 OS from the Boot Sector Up

> *No libraries underneath. Just the boot sector, the kernel and me.*

An operating system written in C and x86 assembly, with a custom BIOS boot sector and a freestanding kernel. It has paging with per-task address spaces, preemptive Ring 0/3 multitasking, `fork`/`exec`, a persistent filesystem and an ELF loader. Boot-time self-tests report PASS/FAIL, and `make test` fails the build on any failure. Developed and tested under QEMU.

🔗 **[View Project →](https://github.com/ria0304/Lumen)**

```
✦ Custom BIOS boot sector             ✦ Paging + bitmap frame allocator
✦ Preemptive Ring 0/3 multitasking    ✦ 25-number syscall table
✦ ATA driver + LumenFS v2             ✦ ELF loader + text-mode GUI
```

![C](https://img.shields.io/badge/C-A8B9CC?style=flat-square&logo=c&logoColor=black)
![Assembly](https://img.shields.io/badge/x86%20Assembly-6E4C13?style=flat-square)
![QEMU](https://img.shields.io/badge/QEMU-FF6600?style=flat-square&logo=qemu&logoColor=white)

---

### ORVYNE — A Virtual World Built Around Your Home &nbsp; *(In Progress)*

> *Upload your floor plan. Walk into it.*

ORVYNE turns a real floor plan into a walkable 3D home and connects it to wardrobe, try-on, jewellery and Luna assistant workflows. A gateway coordinates independent services (BATISSE, WYA, TryOn, Velaris) behind one account. Live generation depends on those services being configured; CI is running and deployment is not yet set up.

🔗 **[View Project →](https://github.com/ria0304/ORVYNE)**

```
✦ Floor plan → walkable 3D home       ✦ One account across services
✦ React 19 + Three.js frontend        ✦ FastAPI gateway
✦ Pytest · Vitest · Playwright specs  ✦ GitHub Actions CI
```

![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Three.js](https://img.shields.io/badge/Three.js-000000?style=flat-square&logo=three.js&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)

---

## 📚 More Projects

| Project | Description | Tech |
|--------|-------------|------|
| [Luna](https://github.com/ria0304/luna-stylist) | Conversational AI stylist on top of WYA's API: intent routing with an LLM fallback | React · TypeScript · FastAPI |
| [TryOn](https://github.com/ria0304/TryOn) | Clothing screenshot to garment cutout, fitted on a 2D or 3D mannequin · 122 backend tests | React · Three.js · MediaPipe · FastAPI |
| [FairFaceGuard](https://github.com/ria0304/FairFaceGuard) | Fairness audit of deepfake detection across skin-tone groups, with an honest negative result on counterfactual control | PyTorch · Causal ML |
| [HydroDrive-DQN](https://github.com/ria0304/HydroDrive-DQN) | Co-optimises fuel-cell EV energy management and hydrogen supply-chain planning | NumPy · NSGA-II · Flask |
| [Velaris](https://github.com/ria0304/Velaris-From-Inspiration-to-Jewellery-Design) | Text, sketch or photo to jewellery concept render and PDF design brief | React · Generative AI |
| [VisualGuard](https://github.com/ria0304/VisualGuard-LVLM) | Training-free, decoding-time intervention against object hallucination in LVLMs that scores candidate tokens against image evidence; no measured gain over greedy decoding on POPE/MME so far · 324 tests passing | PyTorch · CLIP · Grounding DINO · LLaVA-1.5 |
| [₿ Bitcoin Fraud Detection](https://github.com/ria0304/Bitcoin-Transaction-Fraud-Detection-) | GATv2 + MetaEnsemble stacker on the Elliptic dataset; beats published EvolveGCN baselines on AUC & F1 | PyTorch Geometric · XGBoost |
| [ApexNet](https://github.com/ria0304/ApexNet) | F1 overtaking prediction: five architectures compared (CNN, GAT, LSTM, CNN+LSTM, CNN+GAT) with a leakage-checked race-level split | PyTorch · FastAPI |
| [Sports Analytics Dashboard](https://github.com/ria0304/Sports-performance-analytics-dashboard) | Six-tab live dashboard + a Poisson match model validated walk-forward on 14,460 real matches · 160 tests | React 19 · TypeScript · Recharts |
| [PaperPilot](https://github.com/ria0304/PaperPilot) | Questions in, handwritten A4 pages out: custom canvas renderer + hand-written PDF writer, answers streamed from Claude over SSE | JavaScript · FastAPI · Redis |
| [flowWrite](https://github.com/ria0304/flowWrite--ai-text-humanizer) | Multi-pass NLP pipeline for natural-sounding rewrites with a custom Human Likeness Score | spaCy · SBERT · Ollama |
| [3D Mannequin Viewer](https://github.com/ria0304/3d-mannequin-garment-viewer-) | Garment photo → strap/back detection → 3D dress-form render, with an anti-hallucination confidence gate | Three.js · FastAPI |
| [BookNest+](https://github.com/ria0304/BOOKNEST-) | Mood- and behaviour-driven book recommendations, EPUB reader, book-to-movie mode | TypeScript · React · Node.js |
| [Smart Resale](https://github.com/ria0304/smart-resale) | ML model predicting fair resale prices for used phones & laptops | Scikit-learn · Pandas |

---

## 🔬 Research & IP

### 📄 Research Papers

| Paper | Venue | Status |
|-------|-------|--------|
| [**WYA — From Pixels to Wardrobe:** A Deep Learning and Computer Vision Pipeline for Automated Garment Analysis](https://github.com/ria0304/WYA-Whats-Your-Aesthetic) | **EDGEI 2026** · Springer LNNS (Scopus-indexed) · Paper ID 379 · 11–12 Dec 2026 · [Website](https://edgei.org/) | ✅ Accepted · Camera-ready submitted · Presented |
| [**FairFaceGuard:** An Observational Fairness Audit and a Negative Result on Counterfactual Skin-Tone Control in Deepfake Detection](https://github.com/ria0304/FairFaceGuard) | **IMPACT 2026** · Springer ICT series · BIT Mesra · Paper ID 427 · 4–5 Dec 2026 · [Website](https://impact.bitmesra.ac.in/) | ✅ Accepted · Camera-ready submitted · Presented |
| [**HydroDrive-DQN:** A Deep Reinforcement Learning Framework for Co-Optimizing Fuel-Cell Electric Vehicle Energy Management and Resilient Hydrogen Supply Chains](https://github.com/ria0304/HydroDrive-DQN) | **MARC 2027** · SRHU University, Dehradun · Paper ID 280 · 21–22 Jan 2027 · [Website](https://marc2027.srhu.edu.in/) | ✅ Accepted · Camera-ready submitted |
| [**TryOn:** Decoupling Fast Outfit Composition from Photorealistic Garment Rendering](https://github.com/ria0304/TryOn) | **ComSIA 2027** · Springer LNNS (Scopus-indexed) · University of Delhi & Silicon University · Paper ID 817 · 5–6 Mar 2027 · [Website](https://comsia.in/) | ✅ Accepted · Camera-ready submitted |
| [**VisualGuard:** Evidence-Guided Decoding for Reducing Object Hallucination in LVLMs](https://github.com/ria0304/VisualGuard-LVLM) | **SANKALP 2027** · 9–11 April 2027 · [Website](https://sankalp.iiitm.ac.in/) | 📤 Submitted |
| [**Velaris:** From Inspiration to Jewellery Design](https://github.com/ria0304/Velaris-From-Inspiration-to-Jewellery-Design) | **SOCPROS 2027** · Paper ID 107 · 8–10 Mar 2027 · [Website](https://socpros2027.iitr.ac.in/) | 📤 Submitted |
| [**WYA — What's Your Aesthetic:** Journal Extension](https://github.com/ria0304/WYA-Whats-Your-Aesthetic) | *The Computer Journal*, OUP | 🚧 In progress |
| [**Temporal Evaluation of Graph-Based and Tabular Learning for Illicit Bitcoin Transaction Detection**](https://github.com/ria0304/Bitcoin-Transaction-Fraud-Detection-) | *The Computer Journal*, OUP | 🚧 In progress |

### 📜 Intellectual Property

| Title | Type | Ref. No. | Status |
|-------|------|----------|--------|
| **WYA — What's Your Aesthetic: AI-Powered Personal Styling and Wardrobe Optimization** | Patent Application | 202611124004 A · Filed 16 Oct 2026 | ✅ Published 4 Dec 2026 · Patent Office Journal No. 49/2026 |
| **Greywater: An Intelligent Sensor-Based System for Greywater Quality Monitoring and AI-Assisted Reuse Recommendation** | Patent Application | 202611129556 A · Filed 30 Oct 2026 | ✅ Published 11 Dec 2026 · Patent Office Journal No. 50/2026 |
| **TryOn — Adaptive Warping Method for Garment Fitting on Virtual Mannequins** | Invention Disclosure Form | — | 📝 IDF submitted |
| **Velaris** | Patent draft | — | 📝 Draft submitted |

> Applicant: Manipal University Jaipur, 2026 · Co-inventor with Mitakshi Sinha on all entries · WYA also lists Dr. Jeyakrishnan Venugopal · Greywater also lists Dr. Santosh Rajak and Dr. Shitanshu Jain.

---

## 🛠️ Tech Stack

<div align="center">

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![C](https://img.shields.io/badge/C-A8B9CC?style=flat-square&logo=c&logoColor=black)
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
<br/>
![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?style=flat-square&logo=flask&logoColor=white)
![Three.js](https://img.shields.io/badge/Three.js-000000?style=flat-square&logo=three.js&logoColor=white)
<br/>
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-F7931E?style=flat-square&logo=scikit-learn&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white)
<br/>
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazon-aws&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=github-actions&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)

</div>

---

## 📊 GitHub Stats

<div align="center">
  <img height="160" src="https://github-readme-stats.vercel.app/api?username=ria0304&show_icons=true&theme=tokyonight&hide_border=true&count_private=true" />
  <img height="160" src="https://github-readme-stats.vercel.app/api/top-langs/?username=ria0304&layout=compact&theme=tokyonight&hide_border=true" />
</div>

<div align="center">
  <img src="https://streak-stats.demolab.com?user=ria0304&theme=tokyonight&hide_border=true" />
</div>

---

## 🌱 Currently

- 🏆 **Four papers accepted:** WYA at EDGEI 2026 (presented), FairFaceGuard at IMPACT 2026 (presented), HydroDrive-DQN at MARC 2027 and TryOn at ComSIA 2027
- 📜 Two patent applications published: **WYA** (4 Dec 2026) and **Greywater** (11 Dec 2026)
- 📤 Papers awaiting decision: **VisualGuard**, **Velaris**
- 🚧 Writing up the **Bitcoin GNN** and **WYA** journal papers (*The Computer Journal*, OUP)
- 💎 Building **ORVYNE**

---

<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:3B82F6,100:6EE7B7&height=90&section=footer" />
</div>
