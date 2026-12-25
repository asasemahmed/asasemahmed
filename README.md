<p>
  <a href="https://asemahmed.com">
    <picture>
      <source media="(max-width: 600px)" srcset="assets/hero-phone.svg">
      <img src="assets/hero.svg" width="100%" alt="Asem Ahmed Marwad, AI engineer in Bavaria, Germany. I build AI agents and MCP tools, and I fix the frameworks they run on. A flip-dot sign spells Asem Ahmed with 164 lit dots, one for every pull request I got merged into someone else's project: FastMCP 94, CopilotKit 26, Frontend Quality 18, remote.futrx 13, OpenMausBot 9, others 4.">
    </picture>
  </a>
</p>

I'm studying for a master's in Applied AI at DIT in Deggendorf. You can find me on [my website](https://asemahmed.com), [LinkedIn](https://www.linkedin.com/in/asemabdallah/), [X](https://x.com/asemlogs) and [Kaggle](https://www.kaggle.com/asemabdullah), or write to [assem.marwad@gmail.com](mailto:assem.marwad@gmail.com).

## Open source I contribute to

<p>
  <a href="https://github.com/PrefectHQ/fastmcp/pulls?q=is%3Apr+is%3Amerged+author%3Aasasemahmed">
    <picture>
      <source media="(max-width: 600px)" srcset="assets/fastmcp-phone.svg">
      <img src="assets/fastmcp.svg" width="100%" alt="FastMCP. 94 of my pull requests are merged, and 88 of them carry the bug label. By the part of FastMCP they changed: server 20, command line 15, tools, prompts and resources 14, OpenAPI 12, providers and proxies 10, client 8, sign-in 8, documentation 7.">
    </picture>
  </a>
</p>

**[FastMCP](https://github.com/PrefectHQ/fastmcp)** is the Python framework for building MCP servers and clients, with more than 29,000 stars. My first pull request there was merged in October 2026. Since then it has taken [94 of them](https://github.com/PrefectHQ/fastmcp/pulls?q=is%3Apr+is%3Amerged+author%3Aasasemahmed), and only four people have more commits in the project. Some of what changed:

- One backend that never answers no longer blocks all the others ([#6028](https://github.com/PrefectHQ/fastmcp/pull/6028))
- Proxies pass on annotations, result metadata and plain-text log messages that used to get lost ([#5499](https://github.com/PrefectHQ/fastmcp/pull/5499), [#5500](https://github.com/PrefectHQ/fastmcp/pull/5500), [#5501](https://github.com/PrefectHQ/fastmcp/pull/5501))
- Clients can sign in with ES256 and other RSA and EC keys, where only RS256 worked before ([#5695](https://github.com/PrefectHQ/fastmcp/pull/5695))
- Bulk tool calls keep their structured results ([#5917](https://github.com/PrefectHQ/fastmcp/pull/5917))
- A clock that jumps backwards no longer leaves clients stuck behind the rate limit ([#5689](https://github.com/PrefectHQ/fastmcp/pull/5689))
- The dev inspector starts a server correctly even when its config describes an HTTP deployment ([#6029](https://github.com/PrefectHQ/fastmcp/pull/6029))

Another 70 of my pull requests are merged in these projects:

- **CopilotKit**, 26 in [OpenBot](https://github.com/CopilotKit/OpenBot/pulls?q=is%3Apr+is%3Amerged+author%3Aasasemahmed), [openfuse](https://github.com/CopilotKit/openfuse/pulls?q=is%3Apr+is%3Amerged+author%3Aasasemahmed) and [OpenDots](https://github.com/CopilotKit/OpenDots/pulls?q=is%3Apr+is%3Amerged+author%3Aasasemahmed): pinned coworkers, a view of what changed on a watched page, clearer errors
- **[Frontend Quality](https://github.com/abdelrhmanahmed255/Frontend-Quality/pulls?q=is%3Apr+is%3Amerged+author%3Aasasemahmed)**, 18: a test suite, detection of hardcoded keys, reports for GitHub code scanning
- **[remote.futrx](https://github.com/futrx-com/remote.futrx/pulls?q=is%3Apr+is%3Amerged+author%3Aasasemahmed)**, 13: search in the terminal, renaming chats, safer uploads
- **[OpenMausBot](https://github.com/milind-soni/OpenMausBot/pulls?q=is%3Apr+is%3Amerged+author%3Aasasemahmed)**, 9: OAuth sign-in for MCP servers, a configurable timeout for the local VM
- **[AG-UI](https://github.com/ag-ui-protocol/ag-ui/pulls?q=is%3Apr+is%3Amerged+author%3Aasasemahmed)**, 2, and one each in [Cline](https://github.com/cline/cline/pull/14556) and [delegate-skills](https://github.com/amElnagdy/delegate-skills/pull/135)

## What I've built

<a href="https://fulldots.asemahmed.com"><img src="assets/fulldots.webp" width="100%" alt="The FullDots website: AI coworkers with their own computers. Five penguin coworkers stand in a row under a blue sky, and each one says what it is doing."></a>

**[FullDots](https://github.com/asasemahmed/FullDots)** is a workplace for AI coworkers that you host yourself. Each Dot has a role, a model and, if you want, its own computer with a browser, files and a shell. It asks before it does anything risky, and everything lives in one SQLite file. FullDots started as a fork of CopilotKit's OpenDots. You can try a demo on [its website](https://fulldots.asemahmed.com).

<p align="center">
  <a href="https://fulldots.asemahmed.com"><img src="assets/fulldots-mission-control.webp" width="49%" alt="Mission control in FullDots: every Dot with its current task, its status and its token use"></a>
  <a href="https://fulldots.asemahmed.com"><img src="assets/fulldots-computer.webp" width="49%" alt="A Dot's own computer in FullDots: the Dot compares prices in a browser while the user watches live"></a>
</p>

<br>

<a href="https://github.com/asasemahmed/openboard"><img src="assets/openboard.webp" width="100%" alt="OpenBoard: the open canvas for AI agents. A person and an agent move cards on the same board, and the agent's proposal waits for an answer."></a>

**[OpenBoard](https://github.com/asasemahmed/openboard)** is a canvas you share with your coding agent. The agent maps the code and lays out its plan there over MCP. You select cards, comment, and accept or reject what it proposes. Boards are JSON files in your repository, so you can review them like code. It is still a pre-release.

<br>

<a href="https://cvlogs.com"><img src="assets/cvlogs.webp" width="100%" alt="CVLogs: write your CV with AI, check it against the job, and approve every change. The website, and one suggested change with an Accept button."></a>

**[CVLogs](https://cvlogs.com)** helps you write a CV, check it against a job description and draft the cover letter in English, Arabic or Turkish. The AI proposes single changes and you accept or dismiss each one. You can also connect your own agent over MCP.

<br>

<p align="center">
  <a href="https://msgemail.com"><img src="assets/msgemail.webp" width="49%" alt="MSGEmail, simple, fast and free email"></a>
  <a href="https://github.com/asasemahmed/Multi-View-Image-Classification"><img src="assets/multi-view.webp" width="49%" alt="Multi-View: three photos of one mushroom are joined into one answer"></a>
</p>

- **[MSGEmail](https://msgemail.com)** is free email for university and job applications, with reusable templates and no ads.
- **[Multi-View](https://github.com/asasemahmed/Multi-View-Image-Classification)** recognises 38 mushroom species from three photos of the same mushroom. One ResNet-18 reads every photo, and attention decides how much each photo counts.

## Research

<a href="https://github.com/asasemahmed/visual-defect-detection/blob/main/paper/paper.pdf"><img src="assets/research.webp" width="100%" alt="Finding defects a model has never seen. Four inspection methods, compared on photos of bottles, leather and screws. Beside it, the first page of the paper."></a>

**[Unsupervised Anomaly Detection for Visual Quality Inspection](https://github.com/asasemahmed/visual-defect-detection/blob/main/paper/paper.pdf)** compares an OpenCV baseline with PaDiM, PatchCore and FastFlow. The models learn from photos of good products only. On bottles and leather all three deep learning methods score above 99% image AUROC. The screws lie at a different angle in every photo, and there PatchCore reaches 96.5%, PaDiM 76.0% and FastFlow 71.1%.

I wrote it as a course paper at DIT in 2026, and it is not peer reviewed. The [code, notebook and results](https://github.com/asasemahmed/visual-defect-detection) are public.

## What I work with

Python and TypeScript. For agents, MCP, FastMCP, LangGraph and AG-UI. For vision, PyTorch and OpenCV. Around them, React, FastAPI, Hono, PostgreSQL with pgvector, Redis and Docker.
