# 🛠️ Milestone 3: Data Flow & System Behavior
> **QA Assistant System & Smart AI-Powered Bug Triage**  
> **Team:** Bug Busters1 | **Academic Year:** 2026–2027  
> **Author:** Abd Elrahman Esmat (Backend & Database)

---

## 📌 Table of Contents
1. [Overview](#1-overview)
2. [Data Flow Diagrams (DFD)](#2-data-flow-diagrams-dfd)
3. [Class Diagram](#3-class-diagram)
4. [Sequence Diagram](#4-sequence-diagram)
5. [Activity Diagram](#5-activity-diagram)
6. [State Diagram (Bug Lifecycle)](#6-state-diagram-bug-lifecycle)
7. [System Data Interface & Architecture (SDI)](#7-system-data-interface--architecture-sdi)

---

## 1. Overview
This document specifies the system flow, structural architecture, and behavioral dynamics for the **QA Assistant System & Smart AI-Powered Bug Triage**. It demonstrates how data flows between the client components, the FastAPI backend, the database, and the AI engine.

---

## 2. Data Flow Diagrams (DFD)

### 2.1 DFD Level 0 (Context Diagram)
The Context Diagram represents the overall system boundary and interactions with external entities.

![DFD Level 0](./AI%20Bug%20Triage%20Platform-2026-11-10-152817.png)

### 2.2 DFD Level 1 (Detailed Data Flow)
Detailed breakdown of internal processes, data stores, and message flows.

![DFD Level 1](./AI%20Bug%20Triage%20Platform-2026-11-10-152841.png)

---

## 3. Class Diagram
Object-oriented class structure detailing domain models and service interactions.

![Class Diagram](./BugBusters1_M3_Class_Diagram.png)

---

## 4. Sequence Diagram
Timeline of messages exchanged between the frontend, the FastAPI backend, the database and the AI service. The diagram was drawn from the M3 design; the build keeps its data in SQLite and runs the triage model in-process, so there is no separate AI service to call.

![Sequence Diagram](./AI%20Bug%20Triage%20Platform-2026-11-10-153025.png)

---

## 5. Activity Diagram
Workflow execution logic including input validation, duplicate threshold checking, and human verification steps.

![Activity Diagram](./AI%20Bug%20Triage%20Platform-2026-11-10-153202.png)

---

## 6. State Diagram (Bug Lifecycle)
Finite state transitions for defect management.

![State Diagram](./AI%20Bug%20Triage%20Platform-2026-11-10-153239.png)

---

## 7. System Data Interface & Architecture (SDI)
Three-tier architecture diagram showing boundary components and API interfaces.

![System Data Interface](./Untitled%20diagram-2026-11-10-153429.png)
