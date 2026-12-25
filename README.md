<p>
  <a href="https://asemahmed.com">
    <picture>
      <source media="(max-width: 600px)" srcset="assets/hero-phone.svg">
      <img src="assets/hero.svg" width="100%" alt="Asem Ahmed Marwad, AI engineer in Bavaria, Germany. I build AI agents and MCP tools, and I fix the frameworks they run on. Below, a garden of 164 dots, one for every pull request merged into someone else's project since September 2026: FastMCP 94, CopilotKit 26, Frontend Quality 18, remote.futrx 13, OpenMausBot 9, others 4.">
    </picture>
  </a>
</p>

I'm studying for a master's in Applied AI at DIT in Deggendorf. You can find me on [my website](https://asemahmed.com), [LinkedIn](https://www.linkedin.com/in/asemabdallah/), [X](https://x.com/asemlogs) and [Kaggle](https://www.kaggle.com/asemabdullah), or write to [assem.marwad@gmail.com](mailto:assem.marwad@gmail.com).

## What I've built

<a href="https://github.com/asasemahmed/FullDots"><img src="assets/fulldots.webp" width="100%" alt="FullDots: AI coworkers with their own computers. Five penguin coworkers stand on coloured blocks, each with a name and a job."></a>

**[FullDots](https://github.com/asasemahmed/FullDots)** is a workplace for AI coworkers that you host yourself. Each Dot has a role, a model and, if you want, its own computer with a browser, files and a shell. It asks before it does anything risky, and everything lives in one SQLite file. FullDots started as a fork of CopilotKit's OpenDots. There is more on [its website](https://fulldots.asemahmed.com).

<br>

<a href="https://github.com/asasemahmed/openboard"><img src="assets/openboard.webp" width="100%" alt="OpenBoard: the open canvas for AI agents. A person and an agent move cards on the same board, and the agent's proposal waits for an answer."></a>

**[OpenBoard](https://github.com/asasemahmed/openboard)** is a canvas you share with your coding agent. The agent maps the code and lays out its plan there over MCP. You select cards, comment, and accept or reject what it proposes. Boards are JSON files in your repository, so you can review them like code. It is still a pre-release.

<br>

<p align="center">
  <a href="https://cvlogs.com"><img src="assets/cvlogs.webp" width="49%" alt="CVLogs, an AI career partner"></a>
  <a href="https://msgemail.com"><img src="assets/msgemail.webp" width="49%" alt="MSGEmail, simple, fast and free email"></a>
  <a href="https://edunasser.com"><img src="assets/edunasser.webp" width="49%" alt="EduNasser, a study abroad portal"></a>
  <a href="https://github.com/asasemahmed/Multi-View-Image-Classification"><img src="assets/multi-view.webp" width="49%" alt="Multi-View: three photos of one mushroom are joined into one answer"></a>
</p>

- **[CVLogs](https://cvlogs.com)** helps people write a CV, fit it to a job description and draft the cover letter.
- **[MSGEmail](https://msgemail.com)** is free email for university and job applications, with reusable templates and no ads.
- **[EduNasser](https://edunasser.com)** helps students find programmes and scholarships abroad, then follow each step of their application.
- **[Multi-View](https://github.com/asasemahmed/Multi-View-Image-Classification)** recognises 38 mushroom species from three photos of the same mushroom. One ResNet-18 reads every photo, and attention decides how much each photo counts.

## Open source I contribute to

**[FastMCP](https://github.com/PrefectHQ/fastmcp)** is the Python framework for building MCP servers and clients, and most of my upstream work happens there. It has [94 of my pull requests](https://github.com/PrefectHQ/fastmcp/pulls?q=is%3Apr+is%3Amerged+author%3Aasasemahmed) so far. Four of them:

- One backend that never answers no longer blocks all the others ([#6028](https://github.com/PrefectHQ/fastmcp/pull/6028))
- Bulk tool calls keep their structured results ([#5917](https://github.com/PrefectHQ/fastmcp/pull/5917))
- Clients can sign in with ES256 and other RSA and EC keys, where only RS256 worked before ([#5695](https://github.com/PrefectHQ/fastmcp/pull/5695))
- The dev inspector starts a server correctly even when its config describes an HTTP deployment ([#6029](https://github.com/PrefectHQ/fastmcp/pull/6029))

The other 70 are spread over these projects:

- **CopilotKit**, 26 in [OpenBot](https://github.com/CopilotKit/OpenBot/pulls?q=is%3Apr+is%3Amerged+author%3Aasasemahmed), [openfuse](https://github.com/CopilotKit/openfuse/pulls?q=is%3Apr+is%3Amerged+author%3Aasasemahmed) and [OpenDots](https://github.com/CopilotKit/OpenDots/pulls?q=is%3Apr+is%3Amerged+author%3Aasasemahmed): pinned coworkers, a view of what changed on a watched page, clearer errors
- **[Frontend Quality](https://github.com/abdelrhmanahmed255/Frontend-Quality/pulls?q=is%3Apr+is%3Amerged+author%3Aasasemahmed)**, 18: a test suite, detection of hardcoded keys, reports for GitHub code scanning
- **[remote.futrx](https://github.com/futrx-com/remote.futrx/pulls?q=is%3Apr+is%3Amerged+author%3Aasasemahmed)**, 13: search in the terminal, renaming chats, safer uploads
- **[OpenMausBot](https://github.com/milind-soni/OpenMausBot/pulls?q=is%3Apr+is%3Amerged+author%3Aasasemahmed)**, 9: OAuth sign-in for MCP servers, a configurable timeout for the local VM
- **[AG-UI](https://github.com/ag-ui-protocol/ag-ui/pulls?q=is%3Apr+is%3Amerged+author%3Aasasemahmed)**, 2, and one each in [Cline](https://github.com/cline/cline/pull/14556) and [delegate-skills](https://github.com/amElnagdy/delegate-skills/pull/135)

## Research

<a href="https://github.com/asasemahmed/visual-defect-detection/blob/main/paper/paper.pdf"><img src="assets/research.webp" width="100%" alt="Finding defects a model has never seen. Four inspection methods, compared on photos of bottles, leather and screws. Beside it, the first page of the paper."></a>

**[Unsupervised Anomaly Detection for Visual Quality Inspection](https://github.com/asasemahmed/visual-defect-detection/blob/main/paper/paper.pdf)** compares an OpenCV baseline with PaDiM, PatchCore and FastFlow. The models learn from photos of good products only. On bottles and leather all three deep learning methods score above 99% image AUROC. The screws lie at a different angle in every photo, and there PatchCore reaches 96.5%, PaDiM 76.0% and FastFlow 71.1%.

I wrote it as a course paper at DIT in 2026, and it is not peer reviewed. The [code, notebook and results](https://github.com/asasemahmed/visual-defect-detection) are public.

## What I work with

Python and TypeScript. For agents, MCP, FastMCP, LangGraph and AG-UI. For vision, PyTorch and OpenCV. Around them, React, FastAPI, Hono, PostgreSQL with pgvector, Redis and Docker.
