<p align="center">
  <img src="./assets/midnight-gold-banner.svg" alt="PREMKUMAR — FULL-STACK DEVELOPER | AI ENGINEER — Building Intelligent Digital Experiences" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/premkumar2166">
    <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=500&size=20&duration=3200&pause=1000&color=F4D58D&center=true&vCenter=true&width=680&lines=Full-Stack+Developer;AI+Engineer;RAG+Application+Developer;AI+Agent+Enthusiast;Software+Developer" alt="Full-Stack Developer | AI Engineer | RAG Application Developer | AI Agent Enthusiast | Software Developer" />
  </a>
</p>

<p align="center">
  <sub><strong>Full-Stack Developer</strong> · <strong>AI Engineer</strong> · <strong>RAG Application Developer</strong> · <strong>AI Agent Enthusiast</strong> · <strong>Software Developer</strong></sub>
</p>

---

## Hi there 👋

I'm **Premkumar** (`premkumar2166`), a **Full-Stack Developer** and aspiring **AI Engineer** currently in my second year of a **Bachelor of Computer Applications (BCA)** at **Takshashila University**. I build practical web applications and explore applied AI systems through hands-on personal projects.

---

### About Me

- 🎓 **Education:** Bachelor of Computer Applications (BCA), Second Year — **Takshashila University**
- 💻 **Core Focus:** Full-stack web development, backend REST APIs, and modern AI engineering
- 🧠 **AI Interests:** Machine Learning, **Retrieval-Augmented Generation (RAG)**, **Large Language Models (LLMs)**, and **AI Agents**
- 🛠️ **Experience:** Personal software and AI projects focused on solving practical, real-world problems

---

### Technical Skills

#### Programming
<p>
  <img src="https://img.shields.io/badge/Python-11141C?style=flat-square&logo=python&logoColor=F4D58D" alt="Python" />
  <img src="https://img.shields.io/badge/JavaScript-11141C?style=flat-square&logo=javascript&logoColor=F4D58D" alt="JavaScript" />
</p>

#### Frontend
<p>
  <img src="https://img.shields.io/badge/HTML5-11141C?style=flat-square&logo=html5&logoColor=F4D58D" alt="HTML5" />
  <img src="https://img.shields.io/badge/CSS3-11141C?style=flat-square&logo=css&logoColor=F4D58D" alt="CSS3" />
</p>

#### Backend
<p>
  <img src="https://img.shields.io/badge/Node.js-11141C?style=flat-square&logo=nodedotjs&logoColor=F4D58D" alt="Node.js" />
  <img src="https://img.shields.io/badge/Express.js-11141C?style=flat-square&logo=express&logoColor=F4D58D" alt="Express.js" />
  <img src="https://img.shields.io/badge/REST%20APIs-11141C?style=flat-square&logo=fastapi&logoColor=F4D58D" alt="REST APIs" />
</p>

#### Databases
<p>
  <img src="https://img.shields.io/badge/MongoDB-11141C?style=flat-square&logo=mongodb&logoColor=F4D58D" alt="MongoDB" />
  <img src="https://img.shields.io/badge/SQL-11141C?style=flat-square&logo=mysql&logoColor=F4D58D" alt="SQL" />
</p>

#### AI
<p>
  <img src="https://img.shields.io/badge/Machine%20Learning-11141C?style=flat-square&logo=scikitlearn&logoColor=F4D58D" alt="Machine Learning" />
  <img src="https://img.shields.io/badge/LangChain-11141C?style=flat-square&logo=langchain&logoColor=F4D58D" alt="LangChain" />
  <img src="https://img.shields.io/badge/RAG-11141C?style=flat-square&logo=openai&logoColor=F4D58D" alt="Retrieval-Augmented Generation (RAG)" />
  <img src="https://img.shields.io/badge/LLMs-11141C?style=flat-square&logo=anthropic&logoColor=F4D58D" alt="Large Language Models (LLMs)" />
  <img src="https://img.shields.io/badge/AI%20Agents-11141C?style=flat-square&logo=dependabot&logoColor=F4D58D" alt="AI Agents" />
</p>

#### Tools
<p>
  <img src="https://img.shields.io/badge/Git-11141C?style=flat-square&logo=git&logoColor=F4D58D" alt="Git" />
  <img src="https://img.shields.io/badge/GitHub-11141C?style=flat-square&logo=github&logoColor=F4D58D" alt="GitHub" />
  <img src="https://img.shields.io/badge/n8n-11141C?style=flat-square&logo=n8n&logoColor=F4D58D" alt="n8n" />
  <img src="https://img.shields.io/badge/VS%20Code-11141C?style=flat-square&logo=vscodium&logoColor=F4D58D" alt="VS Code" />
</p>

---

### Featured Projects

#### 1. RAG Chatbot
> Retrieval-Augmented Generation (RAG) document Q&A system with semantic vector search, grounded LLM answers, and source citations.

- **Key Features:**
  - Document ingestion and overlapping text chunking for `.txt`, `.pdf`, and `.docx` files (`pypdf`).
  - Dense 384-dimensional embeddings (`all-MiniLM-L6-v2` via Sentence Transformers) persisted in **ChromaDB** with deterministic IDs.
  - **FastAPI** backend exposing JSON chat & document management APIs (`/api/chat`, `/api/documents`, `/api/documents/upload`, `/health`) alongside a form-based `/chat` endpoint.
  - Grounded generation via **OpenAI** (`gpt-4o-mini`) with HTML escaping, sanitized Markdown rendering (`marked` + `DOMPurify`), and automated unit/API tests.
- **Technologies Used:** `Python` · `FastAPI` · `ChromaDB` · `Sentence Transformers` · `OpenAI API` · `pypdf` · `HTML5` · `CSS3` · `JavaScript`
- **Repository:** [github.com/premkumar2166/RAG-chatbot](https://github.com/premkumar2166/RAG-chatbot)

<br />

#### 2. HEALTHLINK
> Dual-portal healthcare platform connecting patients and doctors with vitals tracking, clinical alerts, messaging, and an educational AI assistant with strict safety guardrails.

- **Key Features:**
  - Role-separated **Patient Health Portal** (`/patient`) and **Doctor Clinical Portal** (`/doctor`) backed by modular REST API routes.
  - Authentication and security controls using JWT, `bcryptjs` password hashing, rate limiting, and input sanitization.
  - Interactive health trend charts (**Recharts**), 3D connection visualization (**Three.js**), telehealth call workflows, and real-time event updates.
  - Educational AI Health Assistant (`/api/ai/assistant`) engineered with explicit safety guardrails that **refuse autonomous medical diagnosis or prescribing/dosage changes** and escalate emergency symptoms, verified with a **Vitest** test suite.
- **Technologies Used:** `Next.js 14` · `React 18` · `TypeScript` · `Tailwind CSS` · `REST APIs` · `Recharts` · `Three.js` · `Vitest`
- **Repository:** [github.com/premkumar2166/HEALTH-LINK](https://github.com/premkumar2166/HEALTH-LINK)

---

### Additional Projects

#### Raider-world
> Multi-page motorcycle products, rider gear, repair services, and buy/sell marketplace web application.

- **Key Features:**
  - Multi-page customer and admin interface covering parts, gear, brands, marketplace listings, diagnostics, and crew chat.
  - Client-side shopping cart state persisted via `localStorage` and interactive bike location mapping using **Leaflet.js**.
- **Technologies Used:** `HTML5` · `CSS3` · `Vanilla JavaScript` · `Leaflet.js` · `localStorage` · `Lucide Icons`
- **Repository:** [github.com/premkumar2166/Raider-world](https://github.com/premkumar2166/Raider-world)

---

### GitHub Contribution Graph

<p align="center">
  <a href="https://github.com/premkumar2166">
    <img src="https://ghchart.rshah.org/D4AF37/premkumar2166" alt="GitHub Contribution Graph for premkumar2166" width="100%" />
  </a>
</p>

<p align="center">
  <sub>If the graph does not load, view live contributions directly on <a href="https://github.com/premkumar2166">github.com/premkumar2166</a>.</sub>
</p>

---

### GitHub Statistics & Top Languages

<p align="center">
  <a href="https://github.com/premkumar2166">
    <img src="https://github-readme-stats.vercel.app/api?username=premkumar2166&show_icons=true&bg_color=11141C&title_color=D4AF37&text_color=F3EBDD&icon_color=F4D58D&border_color=5C451D&hide_border=false" alt="GitHub Statistics for premkumar2166" width="420" />
  </a>
  <a href="https://github.com/premkumar2166">
    <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=premkumar2166&layout=compact&langs_count=6&bg_color=11141C&title_color=D4AF37&text_color=F3EBDD&border_color=5C451D&hide_border=false" alt="Top Programming Languages for premkumar2166" width="350" />
  </a>
</p>

---

### LeetCode Statistics

<p align="center">
  <a href="https://leetcode.com/premkumar55544/">
    <img src="https://leetcard.jacoblin.cool/premkumar55544?theme=dark" alt="LeetCode Statistics for premkumar55544" width="460" />
  </a>
</p>

<p align="center">
  <sub>View problem-solving progress directly on <a href="https://leetcode.com/premkumar55544/">leetcode.com/premkumar55544</a>.</sub>
</p>

---

### Connect

<p align="center">
  <a href="https://www.linkedin.com/in/prem-kumar-4558633b0/">
    <img src="https://img.shields.io/badge/LinkedIn-11141C?style=for-the-badge&logo=linkedin&logoColor=D4AF37" alt="LinkedIn — Prem Kumar" />
  </a>
  <a href="https://leetcode.com/premkumar55544/">
    <img src="https://img.shields.io/badge/LeetCode-11141C?style=for-the-badge&logo=leetcode&logoColor=D4AF37" alt="LeetCode — premkumar55544" />
  </a>
  <a href="mailto:premkumar.k55544@gmail.com">
    <img src="https://img.shields.io/badge/Email-11141C?style=for-the-badge&logo=gmail&logoColor=D4AF37" alt="Email — premkumar.k55544@gmail.com" />
  </a>
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/prem-kumar-4558633b0/">LinkedIn</a> ·
  <a href="https://leetcode.com/premkumar55544/">LeetCode</a> ·
  <a href="mailto:premkumar.k55544@gmail.com">premkumar.k55544@gmail.com</a>
</p>

---

<p align="center">
  <img src="https://komarev.com/ghpvc/?username=premkumar2166&color=D4AF37&labelColor=11141C&style=flat-square&label=PROFILE+VIEWS" alt="Profile Views for premkumar2166" />
</p>
