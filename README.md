<div align="center">

<img src="./banner.png" width="100%" alt="Aditya Amol Kuchekar — DevOps, Platform Engineering, Open Source. Bengaluru, India" />

<br/><br/>

[![Merged](https://img.shields.io/badge/merged_upstream-38_PRs-238636?style=flat-square&labelColor=0D1117)](https://github.com/search?q=is%3Apr+author%3Adev-aditya-hub+is%3Amerged&type=pullrequests)
[![Projects](https://img.shields.io/badge/projects-8-1F6FEB?style=flat-square&labelColor=0D1117)](https://github.com/search?q=is%3Apr+author%3Adev-aditya-hub&type=pullrequests)
[![Focus](https://img.shields.io/badge/focus-Kubernetes_·_CI%2FCD_·_supply_chain-8957E5?style=flat-square&labelColor=0D1117)](#-upstreamcontributions)

</div>

## `> whoami`

I work on **Kubernetes operators, CI/CD platforms, and supply-chain hardening** — almost entirely as upstream
contributions to other people's production code.

My contributions are deliberately narrow: I read a codebase until I find something genuinely wrong with it, then
land the smallest fix that holds, with a test that fails without it. Across 100 pull requests, nearly all are
`fix:` — TLS verification, input validation, workflow injection, ordering bugs, resource leaks.

```yaml
Location:   Bengaluru, India
Education:  Medhavi Skills University
Focus:      Kubernetes operators · CI/CD · Supply-chain security · Observability
Languages:  Go · Python · Rust · C · Bash
Open to:    GSoC · LFX Mentorship · upstream collaboration
```

---

## `> upstream.contributions`

**38 merged across 8 projects**, from a CNCF Graduated project to a 28k-star editor.
<sub>Merge counts and star counts verified December 2026.</sub>

| Project | Stars | Merged | What I work on |
|---|---:|---:|---|
| [**GreedyBear**](https://github.com/GreedyBear-Project/GreedyBear) · *The Honeynet Project* | 223 | **10 / 10** | Input validation, ORM injection, worker recovery |
| [**OneBusAway/maglev**](https://github.com/OneBusAway/maglev) | 73 | **9** | GTFS correctness, transit API spec conformance |
| [**konflux-ci**](https://github.com/konflux-ci/konflux-ci) | 238 | **6** | Proxy TLS trust, operator reconcile, CI hardening |
| [**riscv-arch-test**](https://github.com/riscv/riscv-arch-test) · *RISC-V International* | 827 | **6** | Test generation, CSR and floating-point coverage |
| [**Graphite**](https://github.com/GraphiteEditor/Graphite) | 28.3k | **3** | Document integrity, node graph history |
| [**vehicle-positions**](https://github.com/OneBusAway/vehicle-positions) | 21 | **2** | Response contracts, persistence |
| [**Jaeger**](https://github.com/jaegertracing/jaeger) · *CNCF Graduated* | 23.5k | **1** | MCP server protocol fix |

Also in flight: [chaos-mesh](https://github.com/chaos-mesh/chaos-mesh) (8k ⭐),
[KubeEdge](https://github.com/kubeedge/kubeedge) (7.6k ⭐) and
[KubeEdge/ianvs](https://github.com/kubeedge/ianvs) — recovery paths, goroutine leaks, duplicate scheduling.

---

## `> selected.fixes`

### Security & hardening

- **[Strip client `X-Auth-Request-*` headers](https://github.com/konflux-ci/konflux-ci/pull/9462)** — `konflux-ci`
  <br><sub>The reverse proxy trusted identity headers a client could set itself.</sub>
- **[Verify Tekton Results TLS in the UI proxy](https://github.com/konflux-ci/konflux-ci/pull/10444)** — `konflux-ci`
  <br><sub>Off OpenShift the proxy skipped certificate verification while sending an impersonation-capable token. Added per-route CA trust and refactored three routes onto one shared reconcile.</sub>
- **[Audit changed workflows with zizmor](https://github.com/konflux-ci/konflux-ci/pull/10063)** — `konflux-ci`
  <br><sub>GitHub Actions static analysis in CI, pinned by digest and version-tracked by Renovate.</sub>
- **[Clamp attacker-controlled event fields](https://github.com/GreedyBear-Project/GreedyBear/pull/1834)** — `GreedyBear`
  <br><sub>A single malformed honeypot event rejected the whole ingest batch.</sub>
- **[Reject relation names in the feeds ordering parameter](https://github.com/GreedyBear-Project/GreedyBear/pull/1786)** — `GreedyBear`
  <br><sub>User input reached Django's ORM ordering, exposing traversal across relations.</sub>
- **[Reject remote deltas whose stored ID is not their content hash](https://github.com/GraphiteEditor/Graphite/pull/5118)** — `Graphite`
  <br><sub>Collaborative document integrity: a peer could claim an ID that did not match its payload.</sub>

### Correctness & reliability

- **[Recover event batches stuck in processing after a worker crash](https://github.com/GreedyBear-Project/GreedyBear/pull/1600)** — `GreedyBear`
- **[Stop `read_skill` sending the skill body twice](https://github.com/jaegertracing/jaeger/pull/9307)** — `Jaeger`
- **[Fix removing a history step after a node's inputs shrink](https://github.com/GraphiteEditor/Graphite/pull/5029)** — `Graphite`
- **[Ignore `shape_dist_traveled` that does not increase](https://github.com/OneBusAway/maglev/pull/1536)** — `maglev`
- **[Emit the final instruction instead of dropping it](https://github.com/riscv/riscv-arch-test/pull/1556)** — `riscv-arch-test`

---

## `> tech.stack`

### Languages

<table>
<tr>
<td align="center" width="96"><img src="https://skillicons.dev/icons?i=go" width="60" height="60" /><br><sub><b>Go</b></sub></td>
<td align="center" width="96"><img src="https://skillicons.dev/icons?i=python" width="60" height="60" /><br><sub><b>Python</b></sub></td>
<td align="center" width="96"><img src="https://skillicons.dev/icons?i=rust" width="60" height="60" /><br><sub><b>Rust</b></sub></td>
<td align="center" width="96"><img src="https://skillicons.dev/icons?i=c" width="60" height="60" /><br><sub><b>C</b></sub></td>
<td align="center" width="96"><img src="https://skillicons.dev/icons?i=bash" width="60" height="60" /><br><sub><b>Bash</b></sub></td>
</tr>
</table>

### Platform & Infrastructure

<table>
<tr>
<td align="center" width="96"><img src="https://skillicons.dev/icons?i=kubernetes" width="60" height="60" /><br><sub><b>Kubernetes</b></sub></td>
<td align="center" width="96"><img src="https://skillicons.dev/icons?i=docker" width="60" height="60" /><br><sub><b>Docker</b></sub></td>
<td align="center" width="96"><img src="https://skillicons.dev/icons?i=githubactions" width="60" height="60" /><br><sub><b>Actions</b></sub></td>
<td align="center" width="96"><img src="https://skillicons.dev/icons?i=git" width="60" height="60" /><br><sub><b>Git</b></sub></td>
<td align="center" width="96"><img src="https://skillicons.dev/icons?i=linux" width="60" height="60" /><br><sub><b>Linux</b></sub></td>
</tr>
</table>

### Backend & Data

<table>
<tr>
<td align="center" width="96"><img src="https://skillicons.dev/icons?i=django" width="60" height="60" /><br><sub><b>Django</b></sub></td>
<td align="center" width="96"><img src="https://skillicons.dev/icons?i=postgres" width="60" height="60" /><br><sub><b>Postgres</b></sub></td>
<td align="center" width="96"><img src="https://skillicons.dev/icons?i=elasticsearch" width="60" height="60" /><br><sub><b>Elasticsearch</b></sub></td>
<td align="center" width="96"><img src="https://skillicons.dev/icons?i=prometheus" width="60" height="60" /><br><sub><b>Prometheus</b></sub></td>
</tr>
</table>

**Also:** controller-runtime · Kubebuilder · Tekton · cert-manager · Kustomize · Helm · Kind · envtest · Ginkgo

---

## `> github.signals`

<div align="center">

<img height="165" src="https://github-readme-stats.vercel.app/api?username=dev-aditya-hub&show_icons=true&count_private=true&hide_border=true&theme=github_dark&bg_color=0D1117&title_color=58A6FF&icon_color=58A6FF" alt="stats" />
<img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=dev-aditya-hub&layout=compact&langs_count=6&hide_border=true&theme=github_dark&bg_color=0D1117&title_color=58A6FF" alt="languages" />

</div>

---

## `> connect`

<div align="center">

<a href="https://www.linkedin.com/in/adityaamolkuchekar/">
<img src="https://img.shields.io/badge/LINKEDIN-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/>
</a>
&nbsp;
<a href="mailto:adityakuchekar0077@gmail.com">
<img src="https://img.shields.io/badge/EMAIL-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/>
</a>
&nbsp;
<a href="https://github.com/search?q=is%3Apr+author%3Adev-aditya-hub+is%3Amerged&type=pullrequests">
<img src="https://img.shields.io/badge/MERGED_WORK-181717?style=for-the-badge&logo=github&logoColor=white" alt="Merged pull requests"/>
</a>

<br/><br/>

**Open to GSoC and LFX Mentorship in Kubernetes, CI/CD and supply-chain security.**

[![Email me](https://img.shields.io/badge/adityakuchekar0077@gmail.com-58A6FF?style=for-the-badge&labelColor=0D1117&logo=gmail&logoColor=58A6FF)](mailto:adityakuchekar0077@gmail.com)

<br/>

<sub><i>The bug is always in the part everyone assumed was fine.</i></sub>

</div>
