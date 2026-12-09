# Linux Exam Monitoring

### See the work behind the submitted code

Built by **[Ayush Sharma](https://github.com/SharmaAyush1009)**.

A Linux programming-exam monitoring system that connects the candidate's working
session to the examiner's review. Start an exam, record terminal and Vim activity,
restrict network access, then inspect the session history alongside the saved
answer—all through one client–server workflow.

**[Architecture and recorded observations (PDF)](PROJECT_OVERVIEW.pdf)**

## What the system does

The candidate works with a managed terminal, Vim and the installed compiler on a
Linux machine. An examiner controls the exam from a browser. The system retains
the activity needed to understand how a solution developed: terminal input and
output, editor observations, executed programs, selected policy findings and
saved answer files.

| During an exam | System behavior |
|---|---|
| The examiner starts an assigned exam | The client detects the assignment, applies the exam policy and opens its managed terminal. |
| The candidate edits, compiles and runs code | Terminal activity, Vim observations and external-program execution are recorded for the candidate's attempt. |
| An additional terminal or selected prohibited tool is detected | A candidate notice and a review finding are produced; the dashboard can show an alert. |
| The managed terminal is closed | The desktop launcher reopens it while the exam remains active. |
| The backend is temporarily unavailable | Already recorded activity remains in the local buffer for later delivery. |
| The exam ends | Saved answers are collected, pending evidence is delivered and the earlier network policy is restored. |

## Architecture

```mermaid
flowchart TB
    UI["Examiner dashboard · React"]
    subgraph CLIENT[Linux client]
      WORK["Terminal, Vim and execution observations"]
      AGENT["Go agent"]
      BUFFER["Local event buffer"]
      WORK --> AGENT
      AGENT --> BUFFER
      BUFFER --> AGENT
    end
    subgraph SERVER[Central server]
      API["FastAPI backend"]
      DB["PostgreSQL"]
      API --> DB
    end
    UI -->|"Start / End and evidence requests · HTTP"| API
    AGENT -->|"Assignments, activity batches and heartbeats · HTTP"| API
    API -->|"Acknowledgement after commit"| AGENT
    API -->|"Update notifications · WebSocket"| UI
```

### 1. Exam control

An exam contains shared timing and policy. Each candidate's attempt has its own
session, so candidates taking the same exam keep separate histories and review
records.

The dashboard sends Start and End actions to the backend through HTTP. A client
poller, started with the machine, asks the backend for its assignment. A LIVE
assignment starts local monitoring; End or the local deadline stops the session
and invokes cleanup. The client initiates these connections.

### 2. Activity collection and network policy

The Go service creates a **pseudo-terminal (PTY)** for the candidate shell. This
allows it to retain terminal input/output while Bash, Vim and compiled programs
run on the candidate machine. Student programs run under an ordinary account;
the supervisor owns the monitoring and policy responsibilities.

A Vim integration supplies structured editing observations. Linux audit records
identify external programs, and process inspection detects selected prohibited
tools and additional terminals. An **nftables allow-list** permits approved
network destinations during the exam and restores the earlier rules afterward.

### 3. Local recording and acknowledged delivery

Events are stored in a protected local buffer before upload. Each client sends
its own session's events in HTTP batches. The backend validates and stores them
in PostgreSQL, then acknowledges committed progress.

If communication fails, pending events remain available for retry. Per-session
sequence checks identify repeated deliveries without adding duplicate event
rows. Local cleanup removes acknowledged history while preserving pending data.
This separates recording on the client from delivery to the server.

### 4. Dashboard updates and review

After storing new information, the backend sends a small **WebSocket
notification** to connected dashboards. The browser retrieves the updated
records through HTTP. The agent communicates with the backend, while the
dashboard obtains the review data from that backend.

**xterm.js** reconstructs terminal output for replay. The examiner can inspect
the event timeline, flagged activity, saved final answers and question-wise
summaries. Typing summaries use recorded Vim activity; cohort views include
means, medians and high-outlier comparisons when enough candidates qualify.

Replay covers the managed terminal. Other applications can produce selected
execution or process findings. Findings supply context for a human review
decision.

## Why these technologies

| Technology | Responsibility and reason |
|---|---|
| Go | Compiled client service with concurrent capture, monitoring and delivery tasks. |
| Linux PTYs, Vim integration and auditd | Complementary records of terminal interaction, editing and program execution. |
| systemd and nftables | Local service lifecycle and reversible network policy. |
| FastAPI and PostgreSQL | Central assignments, structured communication and transactional event storage. |
| React/TypeScript and xterm.js | Examiner workflow and terminal reconstruction in the browser. |
| HTTP and WebSocket | Request-based controls/uploads plus persistent dashboard update notifications. |

## Recorded evaluation

### Installed-client workflow

A **20-minute test used one installed graphical Linux VM client**, with mostly
automated activity driving actual Bash, Vim and compiler processes.

- **3,610 of 3,610 locally recorded events** matched PostgreSQL by sequence,
  event type and complete payload.
- Automatic terminal opening and reopening, editing, compilation and replay
  were exercised.
- All **three saved answer files** were collected; downloaded contents were
  checked using SHA-256 checksums.
- A planned API interruption left activity buffered locally. Delivery caught up
  afterward, with no pending records at the end.
- Normal End stopped the session service and restored the original firewall.

### Concurrent backend workload

A separate workload used **20 simulated API clients** with independent
identities and sessions, sending generated records to the real backend and
PostgreSQL.

| Check | Target / scope | Recorded result |
|---|---|---|
| Event ingestion | Complete generated event set in the staggered run | **16,120 accepted; zero rejected** |
| Heartbeat response | p99 below **1.000 s** | **4.281 s**; target missed |
| Successful batch responses | Observed request timing in that run | p99 **4.500 s** |

p99 is the response-time threshold covering approximately 99% of the measured
requests. The simulation used generated API traffic; the complete desktop-agent
workflow was tested separately on one installed client.

## Engineering observations

- **Complete storage and fast responses are separate checks.** Recorded events
  reached the database, while the concurrent workload exposed response-time
  limits.
- **A timed-out response can follow a committed write.** Retained pending events
  and duplicate recognition make retries useful without duplicating records.
- **Storage and retrieval need separate verification.** An earlier slow
  large-response path did not imply that the corresponding database records
  were missing; client-to-database comparison checked that independently.
- **End-of-exam cleanup is part of the workflow.** Final answers, delivery and
  policy restoration were checked alongside capture and replay.

## Current scope and next steps

The current target is a supervised, managed Linux environment. Next steps are
several installed clients in a physical lab, improved concurrent response times,
stronger controls around pre-existing network connections, and calibration of
review signals using representative student activity.

## Source availability

Implementation source and deployment scripts are currently private. This
repository documents the architecture, design choices and recorded behavior.

Project questions: **[Ayush Sharma](https://github.com/SharmaAyush1009)**.
