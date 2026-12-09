# Linux Exam Monitoring

### Operating-system-level monitoring for supervised programming labs

Built by **[Ayush Sharma](https://github.com/SharmaAyush1009)**.

A Linux exam-monitoring system that gives examiners a record of the programming
process alongside the submitted code. It brings managed-terminal activity,
Vim editing observations, program execution, exam-time network restrictions and
review tools into one workflow.

**[Read the public project overview (PDF)](PROJECT_OVERVIEW.pdf)**

## The problem

Programming assessments involve work in terminals, editors and compilers. The
final program shows the answer, while an examiner may also need context about
how it developed and which activities occurred during the exam. This project
focuses on that native Linux workflow in an institution-managed, supervised lab.

## Implemented capabilities

- Centrally start and end an assigned exam session.
- Record managed-terminal activity and provide session replay.
- Retain Vim editing observations and external-program execution records.
- Apply an exam-specific network allow-list and restore normal policy afterward.
- Preserve recorded activity locally during temporary delivery interruptions.
- Collect saved final answers and associate evidence with individual attempts.
- Present flagged activity, per-question summaries and an examiner review screen.

## System at a glance

| Component | Responsibility |
|---|---|
| Linux client service | Session activity collection and local exam policy. |
| Central backend | Exam assignments, activity storage and review summaries. |
| Examiner dashboard | Exam control, replay, final answers and human review. |

The broad stack is **Go and Linux** on the client, **Python/FastAPI and
PostgreSQL** on the server, and **React/TypeScript** in the dashboard.

## Design priorities

- **Native programming workflow:** retain the terminal, editor and compiler used
  in laboratory assessments.
- **Evidence continuity:** keep recorded activity available through temporary
  interruptions and connect it to the final saved answer.
- **Reversible restrictions:** return machines to their earlier network policy
  when the exam ends.
- **Contextual review:** provide evidence and review signals for an examiner's
  decision.

## Recorded evaluation

| Scope | Recorded result |
|---|---|
| One installed graphical Linux VM client, 20 minutes | All **3,610 locally recorded events** matched central records; saved answers, replay, terminal reopening and interruption recovery were checked. |
| Separate server test with 20 simulated API clients | **16,120 generated events accepted**, with no rejected events in the staggered run. |
| Heartbeat responsiveness in that simulation | **Target:** p99 below 1.000 s. **Recorded:** p99 4.281 s; response-time improvement remains work to complete. |

The end-to-end workflow was exercised on one installed client with mostly
automated activity. The concurrent server workload used generated events from
20 logical clients. The two tests exercise different parts of the system.

## Current development direction

The next priorities are validation with several installed clients and a physical
lab, improved response times under concurrent traffic, stronger network-isolation
checks and calibration of review signals using representative student activity.

## Repository scope

This repository contains the **public project overview and evaluation summary**.
The implementation source, deployment materials, full academic report and raw
test records are maintained privately while development and validation continue.

The PDF is a short public write-up with no academic cover page. It describes
capabilities, broad component roles, design priorities and recorded results.

For project questions, contact the author through
[GitHub](https://github.com/SharmaAyush1009).
