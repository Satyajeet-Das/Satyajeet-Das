<div align="center">

<img src="https://capsule-render.vercel.app/api?type=venom&color=0:0f0c29,50:302b63,100:24243e&height=260&section=header&text=Satyajeet%20Das&fontSize=64&fontColor=ffffff&fontAlignY=40&desc=Backend%20Engineer%20%7C%20Distributed%20Systems%20%7C%20AI%20Infrastructure&descAlignY=62&descSize=18&animation=twinkling" width="100%" alt="Header"/>

<a href="https://github.com/Satyajeet-Das">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=22&duration=3000&pause=900&color=A78BFA&center=true&vCenter=true&multiline=false&width=760&height=50&lines=Building+reliable+distributed+systems+in+Go;Designing+failure-aware+financial+infrastructure;Shipping+low-latency+AI+pipelines;600%2B+DSA+problems+%7C+Codeforces+1200%2B;Open+to+backend+%26+infra+opportunities" alt="Typing animation"/>
</a>

<br/>

[![LinkedIn](https://img.shields.io/badge/LinkedIn-%230077B5.svg?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/satyajeet-das-iiitr)
[![Portfolio](https://img.shields.io/badge/Portfolio-%23000000.svg?style=for-the-badge&logo=vercel&logoColor=white)](https://satyajeetdas.vercel.app)
[![Email](https://img.shields.io/badge/Gmail-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:dassatyajeet123@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-%23121011.svg?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Satyajeet-Das)

<img src="https://komarev.com/ghpvc/?username=Satyajeet-Das&color=blueviolet&style=flat-square&label=PROFILE+VIEWS" alt="Profile views"/>
<img src="https://img.shields.io/github/followers/Satyajeet-Das?style=flat-square&color=blue&labelColor=1a1b27" alt="Followers"/>

</div>

<img src="https://user-images.githubusercontent.com/73097560/115834477-dbab4500-a447-11eb-908a-139a6edaec5c.gif" width="100%" alt="divider"/>

## 👨‍💻 About Me

<table>
<tr>
<td width="55%" valign="top">

```go
type Developer struct {
    Name      string
    College   string
    Focus     []string
    Currently []string
    Fun       string
}

me := Developer{
    Name:    "Satyajeet Das",
    College: "IIIT Raichur, B.Tech CSE (2027)",
    Focus: []string{
        "Distributed Systems",
        "Backend Engineering",
        "AI Infrastructure",
    },
    Currently: []string{
        "go-backup: distributed backup platform",
        "ai-scribe: AI exam scribe for the visually impaired",
    },
    Fun: "600+ DSA problems | Codeforces 1200+",
}
```

</td>
<td width="45%" valign="top" align="center">

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=16&duration=2500&pause=600&color=22D3EE&vCenter=true&width=360&height=130&lines=%24+whoami;satyajeet-das;%24+cat+focus.txt;distributed+systems+%C2%B7+backend+%C2%B7+AI+infra;%24+status;building+go-backup+%26+ai-scribe+%F0%9F%9A%80" alt="Terminal animation"/>

<br/>

🎓 **IIIT Raichur** · B.Tech CSE '27<br/>
⚙️ Go · gRPC · Kafka · PostgreSQL<br/>
🧪 Chaos testing & failure-first design

</td>
</tr>
</table>

---

## 🛠 Tech Stack

<div align="center">

<img src="https://skillicons.dev/icons?i=go,py,ts,js,cpp,postgres&theme=dark" alt="Languages"/>
<br/><sub><b>Languages</b></sub>

<br/>

<img src="https://skillicons.dev/icons?i=nodejs,nestjs,express,fastapi,flask,graphql&theme=dark" alt="Backend"/>
<br/><sub><b>Backend & APIs</b></sub>

<br/>

<img src="https://skillicons.dev/icons?i=kafka,redis,rabbitmq,docker,kubernetes,nginx&theme=dark" alt="Distributed"/>
<br/><sub><b>Distributed Systems & Infra</b></sub>

<br/>

<img src="https://skillicons.dev/icons?i=postgres,mongodb,redis,firebase,prisma&theme=dark" alt="Databases"/>
<br/><sub><b>Databases</b></sub>

<br/>

<img src="https://skillicons.dev/icons?i=pytorch,langchain,huggingface&theme=dark" alt="AI"/>
<br/><sub><b>AI / ML</b></sub>

<br/>

<img src="https://skillicons.dev/icons?i=react,nextjs,redux,tailwind,flutter,socketio&theme=dark" alt="Frontend"/>
<br/><sub><b>Frontend</b></sub>

<br/>

<img src="https://skillicons.dev/icons?i=postman,prometheus,grafana,git,github,vscode&theme=dark" alt="Tools"/>
<br/><sub><b>Tools & Observability</b></sub>

</div>

---

## 🚀 Featured Projects

<table>
<tr>
<td width="50%" valign="top">

### 💳 [PayFlow](https://github.com/Satyajeet-Das/PayFlow)
**Reliable Financial Infrastructure Under Failure**

`NestJS` `TypeScript` `Kafka` `PostgreSQL` `Redis` `Prisma`

- Idempotent APIs + payment state machines
- Concurrency-safe transactions with PostgreSQL row-level locking
- Kafka transactional outbox, dead-letter queues, exponential-backoff retries
- Failure-aware `UNKNOWN` state reconciliation

</td>
<td width="50%" valign="top">

### 🎤 [AI Exam Scribe](https://github.com/Satyajeet-Das/ai-scribe)
**Accessible Exam Platform for Visually Impaired Students**

`Go` `WebSockets` `Redis` `PostgreSQL` `Docker`

- Full-duplex WebSocket audio pipeline (STT → LLM → TTS) in Go
- <500ms latency with goroutines, channels, `sync.Pool`
- Redis-backed FSM + event-sourcing audit trail
- STEM accessibility via graph sonification & LaTeX math narration

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🎥 [CreatorAI](https://github.com/Satyajeet-Das/CreatorAI)
**Video Comparison RAG Assistant**

`FastAPI` `LangGraph` `Qdrant` `Celery` `Redis` `Next.js`

- End-to-end RAG pipeline with hybrid dense+sparse retrieval (BGE + RRF)
- LangGraph state machine orchestration
- Celery/Redis async ingestion workers
- SSE streaming, citation-aware answers in <5s

</td>
<td width="50%" valign="top">

### 📍 [Prisoner Tracking System](https://github.com/Satyajeet-Das/PMS-LTS-Backend)
**Real-Time Location Tracking Platform** · [Live Demo](https://prisoner-tracking.vercel.app)

`Express.js` `TypeScript` `PostgreSQL` `Flutter` `Socket.io`

- WebSocket-based live GPS streaming from Flutter app
- Geofencing breach detection with instant alerts
- JWT RBAC across admin, officer, operational roles
- Concurrent session backend with React-Leaflet visualization

</td>
</tr>
</table>

---

## 📊 GitHub Stats

<div align="center">

<img src="https://github-readme-streak-stats.herokuapp.com/?user=Satyajeet-Das&theme=tokyonight&hide_border=true" height="170" alt="Streak"/>

<br/><br/>

<img src="https://github-readme-activity-graph.vercel.app/graph?username=Satyajeet-Das&theme=tokyo-night&hide_border=true&area=true&custom_title=Contribution%20Activity" width="100%" alt="Activity graph"/>

<br/>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Satyajeet-Das/Satyajeet-Das/output/github-snake-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Satyajeet-Das/Satyajeet-Das/output/github-snake.svg">
  <img alt="Contribution snake animation" src="https://raw.githubusercontent.com/Satyajeet-Das/Satyajeet-Das/output/github-snake-dark.svg" width="100%"/>
</picture>

</div>

---

## 🏆 Achievements

<div align="center">

| 🏅 Achievement | 📊 Details |
|---|---|
| DSA Problems Solved | **600+** across LeetCode, Codeforces, CSES, GeeksForGeeks |
| Codeforces Rating | **1200+** |
| Code Kshetra 2.0 | **Top 600 / 15,000** (New Delhi, Offline Round) |
| Smart India Hackathon | National-level participant |
| Dev Club Lead | Led **30+ members**, organized **3 hackathons**, shipped **5+ products** |

</div>

---

<div align="center">

<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&size=16&duration=4000&pause=1000&color=A78BFA&center=true&vCenter=true&width=600&height=40&lines=Thanks+for+stopping+by!+%E2%9C%A8;Let's+build+something+reliable+together." alt="Footer typing"/>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:24243e,50:302b63,100:0f0c29&height=120&section=footer" width="100%" alt="Footer"/>

</div>
