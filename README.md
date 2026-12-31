<p>
<img src="assets/anton.webp" width="20%" align="middle" alt="Portrait of Anton George">&nbsp;&nbsp;<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
  <img src="assets/header-light.svg" width="75%" align="middle" alt="Anton George, software and AI engineer. Animated drawing: a gateway sends requests to three servers, and when one goes down the other two take its traffic.">
</picture>
</p>

I build backend systems and AI agents, then break them on purpose to see what survives. The drawing above is [RelayLM](https://github.com/antongeorge03/relaylm), my LLM gateway: when a model server dies, its new requests go to the ones still running.

I'm a master's student in computer science at the University of Southern California, graduating in May 2027. **I'm looking for a full-time software, full-stack or AI engineering role** starting after that, anywhere in the US.

[LinkedIn](https://linkedin.com/in/antongeo) · [antongeorge1203@gmail.com](mailto:antongeorge1203@gmail.com) · Los Angeles, CA

## Projects

Every number here was measured, and each README says how.

**[PagerPilot](https://github.com/garima-16/pagerpilot)** finds why a service broke, proposes a fix, asks a human, applies it and checks that it worked. It resolved **45 of 45** injected incidents with no wrong actions. Team of two; I built the Commander agent.<br>
`Python` `LangGraph` `A2A` `Cloud Run`

**[RelayLM](https://github.com/antongeorge03/relaylm)** puts one reliable, OpenAI-compatible address in front of several LLM servers. With one of three simulated servers running 10x slower, smarter routing cut p99 latency from **2.4 s to 250 ms**.<br>
`Go` `gRPC` `Redis` `Prometheus`

**[DocuMind](https://github.com/antongeorge03/documind)** answers questions about your documents, and only when it can quote its source. It gave **57% fewer** wrong or made-up answers than a standard one-prompt setup on 200 questions.<br>
`Python` `FastAPI` `FAISS` `React`

**[AccessPath](https://github.com/antongeorge03/accesspath)** plans walking routes a wheelchair can use, avoiding stairs and broken elevators. Its A* search matched Dijkstra's route cost on all 200 test trips and ran **4.7x faster**.<br>
`Python` `PostGIS` `AWS Lambda` `React Native`

**[DistributeQ](https://github.com/antongeorge03/distributeq)** runs background jobs and keeps them when a worker or Redis dies. I killed one of its two workers mid-run and **all 2,000 jobs** still finished.<br>
`Python` `PostgreSQL` `Redis` `Docker`

**Open source:** I found and reported a bug in [TraceRoot](https://github.com/traceroot-ai/traceroot)'s SQL gateway, and my [fix](https://github.com/traceroot-ai/traceroot/pull/4581) is in review.

## Experience

- **Graduate Research Assistant, USC AI Trust Hub** (Oct 2026 – present). I work on evaluating how trustworthy AI products are.
- **Research Assistant, USC ACE Lab** (Jan – May 2026). I built an interface that adapts to a user's mental workload, which cut task errors by 22%, and a data pipeline for a study of 36 developers working with LLMs.
- **Software Engineering Intern, Nuclear Power Corporation of India** (Jun – Jul 2023). I built a pipeline that collects logs from enterprise servers into one searchable index.

## Education

- **M.S. Computer Science, University of Southern California**, expected May 2027. GPA 3.83/4. Belonging Senator, Viterbi Graduate Student Association.
- **B.E. Computer Engineering, University of Mumbai**, 2025. CGPA 8.88/10.

## Tools I use

- **Languages:** Python, TypeScript, JavaScript, Java, C++, Go, SQL
- **Backend and data:** FastAPI, Spring Boot, Node.js, gRPC, Kafka, Spark, PostgreSQL, Redis, MongoDB
- **AI:** LangGraph, LangChain, RAG, MCP, A2A, PyTorch, FAISS, LLM evaluation
- **Cloud:** AWS, Google Cloud Run, Azure, Docker, Kubernetes, Terraform, GitHub Actions
- **Frontend:** React, React Native, D3.js
