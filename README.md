<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:6EE7B7,100:3B82F6&height=170&section=header&text=Hi%2C%20I'm%20Ria%20👋&fontSize=44&fontColor=ffffff&fontAlignY=52&animation=twinkling" />

  <a href="https://github.com/ria0304">
    <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=21&pause=1100&color=3B82F6&center=true&vCenter=true&width=640&lines=Full-Stack+%26+ML+Engineer;Research+%7C+GNNs+%7C+Generative+AI+%7C+Computer+Vision;3+Papers+Accepted+%C2%B7+EDGEI%2C+IMPACT+%26+MARC;Building+WYA%2C+Velaris+%26+Lumen+OS;I+build+apps+to+solve+problems+I+actually+have" alt="Typing intro" />
  </a>

### 3rd Year CSE & Data Science @ Manipal University Jaipur

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/ria-s-471902330/)
[![Email](https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:0304rias@gmail.com)
[![Portfolio](https://img.shields.io/badge/Portfolio-000000?style=for-the-badge&logo=vercel&logoColor=white)](https://ria0304.github.io/portfolio/)
[![LeetCode](https://img.shields.io/badge/LeetCode-FFA116?style=for-the-badge&logo=leetcode&logoColor=black)](https://leetcode.com/u/RIA_0304/)

![Papers Accepted](https://img.shields.io/badge/Papers_Accepted-3-2ea44f?style=flat-square)
![Papers Submitted](https://img.shields.io/badge/Papers_Submitted-6-8957e5?style=flat-square)
![IDF Accepted](https://img.shields.io/badge/IDF_Accepted-2-f0b429?style=flat-square)
![IDF Submitted](https://img.shields.io/badge/IDF_Submitted-4-f0b429?style=flat-square)
![Open to](https://img.shields.io/badge/Seeking-Summer_2027_Internships-3B82F6?style=flat-square)

</div>

---

## 👩‍💻 About Me

```python
ria = {
    "studying":           "CS & Data Science @ MUJ (3rd year, 2024–2028)",
    "currently_building": [ "ORVYNE" ],
    "shipped":            ["WYA", "Luna", "TryOn"],
    "accepted":           ["WYA @ EDGEI 2026 (Springer LNNS)",
                           "FairFaceGuard @ IMPACT 2026 (Springer ICT)",
                           "HydroDrive-DQN @ MARC 2027 (Springer)"],
    "ip":                 ["WYA — Patent application published, 4 Dec 2026 (Manipal University Jaipur)",
                           "Greywater — IDF Accepted (Manipal University Jaipur, 2026)"],
    "interests":          ["Full-Stack Dev", "Machine Learning", "Graph ML",
                           "Generative AI", "Fairness & Causal ML", "Reinforcement Learning", "Research"],
    "stack":              ["Python", "TypeScript", "React", "FastAPI", "PyTorch", "AWS"],
    "looking_for":        "Summer 2027 internships — SWE · ML · Data Science ",
    "fun_fact":           "I build apps to solve problems I actually have"
}
```

---

## 🏆 Highlights

| | |
|---|---|
| 📄 **3 papers accepted** | **WYA** at EDGEI 2026 (Springer LNNS, Scopus-indexed) 
· **FairFaceGuard** at IMPACT 2026 (Springer ICT series) 
· **HydroDrive-DQN** at MARC 2027 (SRHU University, Dehradun) |
| 📤 **3 papers awaiting decision** | TryOn (ComSIA 2027) 
· VisualGuard (SANKALP 2027) 
· Velaris (SOCPROS 2027) |
| 📜 **IP** | WYA patent application published (No. 202611124004 A) · Greywater IDF accepted · TryOn IDF submitted · Velaris patent draft submitted |
| 🚢 **Shipped** | Production AWS stack (EC2 · S3 · CloudFront · SageMaker) with CI/CD and automated tests |

---

## 🚀 Featured Projects

###  WYA — What's Your Aesthetic &nbsp; *(Flagship)*

> *Ever felt like your style exists but you just can't name it?*

🏆 **Paper accepted at EDGEI 2026** (camera-ready submitted) &nbsp;·&nbsp; 📜 **Patent application published** (No. 202611124004 A, 4 Dec 2026) · Manipal University Jaipur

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

###  Luna — Conversational AI Stylist &nbsp; *(Part of WYA)*

> *Talk to your wardrobe in plain English.*

A conversational frontend on top of WYA's API. A regex intent classifier routes structured queries (outfits, wardrobe search, gap analysis, style explanation) to the right WYA endpoint; open-ended fashion questions fall back to an LLM chain with your real wardrobe as context.

🔗 **[View Project →](https://github.com/ria0304/luna-stylist)**

```
✦ Natural-language intent classifier   ✦ LLM fallback for any fashion question
✦ Routes to WYA's real API             ✦ React + TypeScript
✦ Own FastAPI server (Docker, EC2)     ✦ AWS S3 + CloudFront · JWT auth shared with WYA
```

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazon-aws&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white)

---

###  TryOn — Build, Compare & Perfect Outfits

> *Screenshot a look. Wear it on a mannequin.*

Turns any clothing screenshot into a transparent garment cutout (`rembg`), auto-categorises it with FashionCLIP, and fits it onto a 2D paper-doll or rigged 3D mannequin using MediaPipe BlazePose landmarks and thin-plate-spline warping. Build, save and compare full outfits, then export a magazine-style card. **69 tests at 86% coverage**, run against the real CV models.

🔗 **[View Project →](https://github.com/ria0304/TryOn)** &nbsp;·&nbsp; 📤 Paper submitted · ComSIA 2027 (Paper ID 817) &nbsp;·&nbsp; 📝 IDF filed

![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black)
![Three.js](https://img.shields.io/badge/Three.js-000000?style=flat-square&logo=three.js&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![MediaPipe](https://img.shields.io/badge/MediaPipe-0097A7?style=flat-square&logo=google&logoColor=white)

---

###  FairFaceGuard — Fairness Audit for Deepfake Detection &nbsp; *(Research)*

> *Is the accuracy gap really about skin tone, or about the lighting that comes with it?*

🏆 **Paper accepted at IMPACT 2026** · Springer Information and Communication Technology (ICT) series

A research pipeline that audits a deepfake detector across skin-tone groups. Faces get illuminant-corrected ITA/Fitzpatrick labels, then matched counterfactuals (skin-only, light-only, both) with an automated manipulation check. A frozen EfficientNet-B4 baseline is interrogated three ways: adversarial GRL sweeps, linear probing, and a counterfactual causal test, with bootstrap CIs and a paired permutation test. The accepted paper presents an observational fairness audit together with an honest negative result on counterfactual skin-tone control.

🔗 **[View Project →](https://github.com/ria0304/FairFaceGuard)**

```
✦ Illuminant-corrected ITA / Fitzpatrick labels   ✦ Matched counterfactuals + manipulation check
✦ Adversarial GRL sweeps · linear probing         ✦ Bootstrap CIs · paired permutation test
✦ Frozen EfficientNet-B4 on FaceForensics++       ✦ Negative results reported honestly
```

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![Causal ML](https://img.shields.io/badge/Causal%20ML-8957E5?style=flat-square)
![Fairness](https://img.shields.io/badge/Fairness-2EA44F?style=flat-square)

---

###  HydroDrive-DQN — Adaptive FCEV–Hydrogen Co-Optimization &nbsp; *(Research)*

> *One framework for how a fuel-cell car spends its power and how the hydrogen network behind it is sized.*

🏆 **Paper accepted at MARC 2027** · SRHU University, Dehradun · Paper ID 280 · 21–22 Jan 2027 (camera-ready submitted)

A resilience-aware pipeline that couples fuel-cell EV energy management with hydrogen supply-chain planning. NSGA-II sets system-level priorities, a from-scratch NumPy DQN splits power between fuel cell and battery using live hydrogen and renewable context, a genetic algorithm sizes the supply chain, and a 10,000-scenario Monte Carlo run stress-tests demand satisfaction. Benchmarked against rule-based, thermostat, standard-DQN and MILP-style baselines across WLTP, NEDC, US06 and UDDS cycles.

🔗 **[View Project →](https://github.com/ria0304/HydroDrive-DQN)**

```
✦ From-scratch NumPy Deep Q-Network       ✦ NSGA-II multi-objective priorities
✦ Genetic-algorithm supply-chain sizing   ✦ 10,000-scenario Monte Carlo resilience test
✦ WLTP · NEDC · US06 · UDDS drive cycles  ✦ 17 auto-generated figures · Flask dashboard
```

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?style=flat-square&logo=flask&logoColor=white)
![RL](https://img.shields.io/badge/Reinforcement%20Learning-8957E5?style=flat-square)

---

### Velaris — From Inspiration to Jewellery Design &nbsp; *(Currently Building)*

> *Type it. Sketch it. Upload it. Get a jewellery design you can actually build.*

📤 **Paper submitted · ICDSI 2027** (Paper ID 391)

An AI-powered jewellery design tool that turns text, sketches or inspiration photos into professional concept renders and manufacturer-ready briefs — closing the gap between a customer's idea and a jeweller's workflow.

🔗 **[View Project →](https://github.com/ria0304/Velaris-From-Inspiration-to-Jewellery-Design)**

```
✦ Text / sketch / photo input          ✦ AI concept image generation
✦ Structured specification sheets      ✦ Exportable PDF design briefs
✦ Manufacturer-ready output            ✦ Planned: multi-view & cost estimation
```

**Core flow:** input (text / sketch / photo) → AI concept image → spec sheet (type, metal, stone, cut, style, setting, occasion) → PDF for jeweller quotation.

![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black)
![AI](https://img.shields.io/badge/Generative%20AI-FF6F00?style=flat-square&logo=openai&logoColor=white)
![PDF](https://img.shields.io/badge/PDF%20Export-EC1C24?style=flat-square&logo=adobeacrobatreader&logoColor=white)

---

## 📚 More Projects

| Project | Description | Tech |
|--------|-------------|------|
| [Lumen](https://github.com/ria0304/Lumen) | 32-bit x86 OS from a raw boot sector: paging, preemptive Ring 0/3 multitasking, `fork`/`exec`, 25 syscalls, ATA driver, persistent FS, ELF loader | C · x86 ASM · NASM · QEMU |
| [VisualGuard](https://github.com/ria0304/VisualGuard-LVLM) | Training-free, decoding-time method that reduces object hallucination in LVLMs by scoring candidate tokens against image evidence · 297 tests | PyTorch · CLIP · Grounding DINO · LLaVA-1.5 |
| [₿ Bitcoin Fraud Detection](https://github.com/ria0304/Bitcoin-Transaction-Fraud-Detection-) | GATv2 + MetaEnsemble stacker on the Elliptic dataset; beats published EvolveGCN baselines on AUC & F1 | PyTorch Geometric · XGBoost |
| [ApexNet](https://github.com/ria0304/ApexNet) | F1 overtaking prediction — five architectures compared (CNN, GAT, LSTM, CNN+LSTM, CNN+GAT) with a leakage-checked race-level split | PyTorch · FastAPI |
| [Sports Analytics Dashboard](https://github.com/ria0304/Sports-performance-analytics-dashboard) | Six-tab live dashboard + a Poisson match model validated walk-forward on 14,460 real matches · 160 tests | React 19 · TypeScript · Recharts |
| [PaperPilot](https://github.com/ria0304/PaperPilot) | Questions in, handwritten A4 pages out — custom canvas renderer + hand-written PDF writer, answers streamed from Claude over SSE | JavaScript · FastAPI · Redis |
| [flowWrite](https://github.com/ria0304/flowWrite--ai-text-humanizer) | Multi-pass NLP pipeline for natural-sounding rewrites with a custom Human Likeness Score | spaCy · SBERT · Ollama |
| [3D Mannequin Viewer](https://github.com/ria0304/3d-mannequin-garment-viewer-) | Garment photo → strap/back detection → 3D dress-form render, with an anti-hallucination confidence gate | Three.js · FastAPI |
| [BookNest+](https://github.com/ria0304/BOOKNEST-) | Mood- and behaviour-driven book recommendations, EPUB reader, book-to-movie mode | TypeScript · React · Node.js |
| [Smart Resale](https://github.com/ria0304/smart-resale) | ML model predicting fair resale prices for used phones & laptops | Scikit-learn · Pandas |

---

## 🔬 Research & IP

### 📄 Research Papers

| Paper | Venue | Status |
|-------|-------|--------|
| [ **WYA — From Pixels to Wardrobe:** A Deep Learning and Computer Vision Pipeline for Automated Garment Analysis](https://github.com/ria0304/WYA-Whats-Your-Aesthetic) | **EDGEI 2026** · Springer LNNS (Scopus-indexed) · Paper ID 379 · 11–12 Dec 2026 · [Website](https://edgei.org/) | ✅ Accepted · Camera-ready submitted |
| [ **FairFaceGuard:** An Observational Fairness Audit and a Negative Result on Counterfactual Skin-Tone Control in Deepfake Detection](https://github.com/ria0304/FairFaceGuard) | **IMPACT 2026** · Springer ICT series · BIT Mesra · Paper ID 427 · 4–5 Dec 2026 · [Website](https://impact.bitmesra.ac.in/) | ✅ Accepted · Camera-ready submitted · Presentation done |
| [ **HydroDrive-DQN:** A Deep Reinforcement Learning Framework for Co-Optimizing Fuel-Cell Electric Vehicle Energy Management and Resilient Hydrogen Supply Chains](https://github.com/ria0304/HydroDrive-DQN) | **MARC 2027** · SRHU University, Dehradun · Paper ID 280 · 21–22 Jan 2027 · [Website](https://marc2027.srhu.edu.in/) | ✅ Accepted · Camera-ready submitted |
| [ **TryOn:** Decoupling Fast Outfit Composition from Photorealistic Garment Rendering](https://github.com/ria0304/TryOn) | **ComSIA 2027** · Springer LNNS (Scopus-indexed) · University of Delhi & Silicon University · Paper ID 817 · 5–6 Mar 2027 · [Website](https://comsia.in/) | 📤 Submitted |
| [ **VisualGuard** — Evidence-Guided Decoding for Reducing Object Hallucination in LVLMs](https://github.com/ria0304/VisualGuard-LVLM) | **SANKALP 2027** · 21–23 Jan 2027 · [Website](https://sankalp.iiitm.ac.in/) | 📤 Submitted |
| [ **Velaris** — From Inspiration to Jewellery Design](https://github.com/ria0304/Velaris-From-Inspiration-to-Jewellery-Design) | *SOCPROS 2027* · Paper ID 107 · 5–7 Mar 2027 · [Website](https://socpros2027.iitr.ac.in/) | 📤 Submitted |
| [ **WYA — What's Your Aesthetic:** Journal Extension](https://github.com/ria0304/WYA-Whats-Your-Aesthetic) | *The Computer Journal*, OUP | 🚧 In progress |
| [ **Temporal Evaluation of Graph-Based and Tabular Learning for Illicit Bitcoin Transaction Detection**](https://github.com/ria0304/Bitcoin-Transaction-Fraud-Detection-) | *The Computer Journal*, OUP | 🚧 In progress |

### 📜 Intellectual Property

| Title | Type | Ref. No. | Status |
|-------|------|----------|--------|
| **WYA — What's Your Aesthetic: AI-Powered Personal Styling and Wardrobe Optimization** | Patent Application | 202611124004  · Filed 16 Oct 2026 | ✅ Published 4 Dec 2026 · Patent Office Journal No. 49/2026 |
| **TryOn — Adaptive Warping Method for Garment Fitting on Virtual Mannequins** | Invention Disclosure Form | — | 📝 IDF submitted |
| **Greywater** | Invention Disclosure Form | — | ✅ IDF Accepted · fee paid, filing in process |
| **Velaris** | Patent draft | — | 📝 Draft submitted |

> Applicant: Manipal University Jaipur, 2026 · Co-inventor with Mitakshi Sinha on all entries; WYA also lists Dr. Jeyakrishnan Venugopal.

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

- 🏆 **Three papers accepted:** WYA at EDGEI 2026, FairFaceGuard at IMPACT 2026 and HydroDrive-DQN at MARC 2027
- 📜 WYA patent application published (4 Dec 2026) · Greywater IDF accepted at Manipal University Jaipur
- 📤 Papers awaiting decision: **TryOn**, **VisualGuard**, **Velaris**
- 🚧 Writing up the **Bitcoin GNN** and **WYA** journal papers (*The Computer Journal*, OUP)
- 💎 Building **ORVYNE**

---

<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:3B82F6,100:6EE7B7&height=90&section=footer" />
</div>
