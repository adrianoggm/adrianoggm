<div align="center">

# Adriano García-Giralda Milena

<a href="https://adrianoggm.github.io/">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=20&duration=3200&pause=900&color=2F81F7&center=true&vCenter=true&width=640&lines=Software+%26+DevOps+Engineer+%40+INNOVASUR;Smart+City+data%3A+from+vendor+API+to+Kubernetes;Federated+learning+research+%40+University+of+Granada" alt="Software & DevOps Engineer @ INNOVASUR · Smart City data, from vendor API to Kubernetes · Federated learning research @ University of Granada" />
</a>

<p>
  <a href="https://adrianoggm.github.io/"><img src="https://img.shields.io/badge/Portfolio-1f2937?style=flat-square&logo=githubpages&logoColor=white" alt="Portfolio" /></a>
  <a href="https://www.linkedin.com/in/adriano-garc%C3%ADa-giralda-milena-7b7a152a9/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="mailto:adrianogarciagiraldamilena@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=flat-square&logo=gmail&logoColor=white" alt="Email" /></a>
  <a href="https://x.com/adrianolol12345"><img src="https://img.shields.io/badge/X-000000?style=flat-square&logo=x&logoColor=white" alt="X" /></a>
</p>

</div>

I turn messy real-world data (dozens of vendor APIs, IoT devices, cameras and municipal systems) into products that work, and then I keep them running in production. In the lab I research **federated learning at the edge** and what survives when you turn a time series into an image.

<div align="center">

| **50+** | **100+** | **200+** | **🥈** |
|:---:|:---:|:---:|:---:|
| API & IoT integrations shipped | municipalities on the Smart City platform I build | clients on the Kubernetes infra I help run | HackForGood UGR 2024 |

</div>

## 🔭 Right now

- 🏙️ **Backend & data engineering @ INNOVASUR:** NestJS and Python microservices, ETL pipelines, RabbitMQ and time-series storage for a Smart City platform.
- ☸️ **DevOps (since Oct 2026):** Kubernetes (k3s) clusters, GitLab CI/CD and Jenkins, Traefik ingress and TLS, a Harbor registry, SOPS-encrypted secrets and Grafana.
- 🚗 **Low-Emission Zones:** plate-recognition events, vehicle authorisation and administrative integrations. I was part of the Parla rollout on Kubernetes, with Keycloak SSO and a DMZ-separated edge.
- 🔬 **Research @ MYDASS / OnTheEdge (UGR):** stress detection with Edge–Fog–Cloud computing, federated learning and time-series reconstruction.
- 🎓 **Next:** a PhD on intelligent, distributed systems.

## ⭐ Featured projects

| Project | What it is | Stack |
|---|---|---|
| **[Onion-FL](https://github.com/adrianoggm/Onion-FL)** | Hierarchical federated-learning framework (edge → fog → cloud): trees of any depth, a virtual-clock simulator and real runs over MQTT. Includes SCAFFOLD, FedNova, FedDyn, MOON, robust aggregation, differential privacy and attack simulation. My M.Sc. thesis. | Python · PyTorch · Flower · MQTT · OpenTelemetry |
| **[time-series-image-reconstruction](https://github.com/adrianoggm/time-series-image-reconstruction)** | How much of a time series survives its image? A reproducible benchmark of reconstruction from Recurrence Plots, GASF/GADF and MTF. | Python · pyts · TensorFlow · SciPy |
| **[FinGuard](https://github.com/adrianoggm/FinGuard)** | Conversational banking assistant in Spanish (text and voice). The LLM interprets the request; deterministic services do the actions. | Python · LangGraph · FastAPI · Gemini · Whisper |
| **[MoodPal](https://github.com/adrianoggm/MoodPal)** | Android wellbeing app built in 48 h. 🥈 2nd prize at HackForGood UGR 2024 (Telefónica Chair), then the national phase. | Java · Android |
| **[TrueBeamControl](https://github.com/adrianoggm/TrueBeamControl)** | Daily quality-control dashboard for a medical linear accelerator (Varian TrueBeam), with tolerance lines. | Python · Streamlit |

<details>
<summary><b>🔒 Work that lives behind the firewall</b> (private, at INNOVASUR)</summary>
<br/>

- **50+ vendor connectors:** cameras and LPR, LoRaWAN sensors, GPS trackers, parking, waste and environmental platforms. Each handles auth, pagination, retries, batching and RabbitMQ fan-out.
- **Bus positioning and ETA prediction** algorithms for public-transport screens.
- **Analytics as code:** Power BI semantic models and reports on Microsoft Fabric and Azure warehouses, plus Bold BI dashboards.
- **Production operations:** multi-cluster Kubernetes, safe rollouts on nodes short on disk, certificate renewals and incident diagnosis.
- **Generative AI in production:** Gemini and LLM integrations, kept away from the deterministic paths.

</details>

## 🛠️ Stack

<p align="center">
  <img src="https://skillicons.dev/icons?i=python,ts,js,java,cpp,kotlin,rust" alt="Python, TypeScript, JavaScript, Java, C++, Kotlin, Rust" /><br/><br/>
  <img src="https://skillicons.dev/icons?i=nestjs,fastapi,nodejs,react,rabbitmq,redis" alt="NestJS, FastAPI, Node.js, React, RabbitMQ, Redis" /><br/><br/>
  <img src="https://skillicons.dev/icons?i=mysql,postgres,mongodb,azure,pytorch,sklearn" alt="MySQL, PostgreSQL, MongoDB, Azure, PyTorch, scikit-learn" /><br/><br/>
  <img src="https://skillicons.dev/icons?i=docker,kubernetes,linux,gitlab,githubactions,jenkins,grafana" alt="Docker, Kubernetes, Linux, GitLab, GitHub Actions, Jenkins, Grafana" />
</p>

<p align="center"><sub>Also: InfluxDB · MQTT · Traefik · Helm · Harbor · SOPS + age · Keycloak · OpenTelemetry · Jaeger · Flower · LangGraph · Microsoft Fabric · Power BI</sub></p>

## 🧭 How I work

<details>
<summary><b>Eleven habits from running production systems</b> (I learned most of them the hard way)</summary>
<br/>

1. **Production is read-only until proven otherwise.** I gather evidence, write the diagnosis and the fix, and only then touch anything.
2. **Verify before shipping, watch while it lands.** Every image is in the registry, the diff shows only what I expect, and I check from outside. "Running" isn't the same as working.
3. **Narrate the waits.** Rollouts and image pulls are where incidents hide, so I report anomalies the moment they appear.
4. **Secrets never travel in clear text.** SOPS + age in the repo, passwords through stdin, never a plaintext copy on disk.
5. **Rehearse irreversible changes.** Schema migrations run against a local copy first.
6. **Write down the traps.** CRLF, missing trailing newlines, `*` in filenames: the next person shouldn't pay for them twice.
7. **Architecture as a shared vocabulary.** Hexagonal + CQRS with the same layers in every service, so anyone can find their way around.
8. **Small, traceable changes.** Ticket → branch → plan → verify → atomic commits → a merge request someone can actually review.
9. **Less code, on purpose.** Does it need to exist? Does the platform already do it? If I take a shortcut, I say so in a comment.
10. **Encode what the team knows.** Playbooks that people and AI agents can both follow, under the same rules.
11. **Be honest about results.** When I re-evaluated my own FL prototype, I found no significant federated-vs-centralised gap and I found data leakage. That's worth more than a pretty chart.

</details>

---

<p align="center">
  <sub>🎓 M.Sc. & B.Sc. Computer Engineering, University of Granada · Erasmus at Università del Salento · 🇪🇸 Spanish (native) · 🇬🇧 English (C1)</sub><br/>
  <b>Building intelligent systems from data to deployment.</b>
</p>
