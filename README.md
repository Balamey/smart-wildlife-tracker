# SMART Wildlife Data: Automated Video Detection, Classification, and Management

> CS Capstone Design 2026-27 · University of San Diego
> **Status:** Sprint 1 (draft). Design and planning are complete. Implementation is in progress.

An automated wildlife data processing system that detects animal activity, filters out irrelevant footage, and organizes relevant clips into a searchable media library. It is built for the **SMART Station**, a solar-powered camera station that pairs close- and long-range cameras and relays footage to a base computer.

Built in collaboration with USD Biology Professor **Keith MacDonald**. The system will initially support wildlife monitoring behind the Shiley Center for Science and Technology, with the potential to scale to partner conservation organizations (currently based in Uganda).

---

## Table of Contents

- [Problem Statement](#problem-statement)
- [Key Features](#key-features)
- [Users and Stakeholders](#users-and-stakeholders)
- [System Architecture](#system-architecture)
- [Tech Stack](#tech-stack)
- [Data Architecture](#data-architecture)
- [Planned Repository Structure](#planned-repository-structure)
- [Getting Started](#getting-started)
- [Success Metrics](#success-metrics)
- [Sprint 1 Status](#sprint-1-status)
- [Roadmap](#roadmap)
- [Ethical and Accessibility Considerations](#ethical-and-accessibility-considerations)
- [Use of AI](#use-of-ai)
- [Team](#team)
- [Project Links](#project-links)

---

## Problem Statement

Conservation researchers rely on tools that don't scale or hold up in the field:

- **Radio collars** (VHF/UHF) track only individual animals, cost roughly $2,000-$3,000 to replace, and when they fail must be shipped worldwide for repair. That process can take 6+ months, and the tracking data is often lost.
- **Motion-triggered trail cameras** offer broader coverage but are exposed to theft, poacher interference, and animal tampering. Footage sits on an SD card that must be retrieved and reviewed by hand.

The SMART Station addresses data *collection*, but it creates a new bottleneck: the volume of video is too large to review manually. This project automates the filtering, organizing, and retrieval of that footage, so researchers spend their time on analysis rather than scrubbing through empty recordings.

## Key Features

**Core (high priority)**

- **Video ingestion:** receive footage transmitted from the SMART Station to the base computer.
- **Animal detection:** distinguish real animal activity from false triggers (wind, vegetation, shadows).
- **Clip extraction:** cut relevant segments from raw video and tag them with detection metadata.
- **Storage reduction:** delete empty footage after a configurable holding period, and keep animal clips long term.
- **Searchable library:** filter clips by species, date range, time of day (day/night), and station.
- **Web dashboard:** system health, processing queue, storage usage, and station connectivity.

**Stretch goals**

- **Species classification** using a pretrained camera-trap classifier, labeling low-confidence clips as "Unknown."
- **Individual re-identification** (exploratory only, outside the core scope).

## Users and Stakeholders

| Role | Goals |
|---|---|
| **Biologist** | Find footage of a specific animal, view date/time of each clip, study species patterns |
| **Environmental Scientist** | Observe animal-environment interaction, get clear footage (including at night) |
| **System Administrator** | Automate ingestion and filtering, optimize storage, monitor cameras and processing |

**Client:** Prof. Keith MacDonald (USD Biology) · **Partners:** wildlife conservation organizations

## System Architecture

A **modular processing pipeline** combined with a **lightweight client-server web application**.

```
Wildlife Video Captured
        ↓
Transmission to Base Computer
        ↓
Video Ingestion
        ↓
Animal Detection (batch)
        ↓                      ┌─ animal found → extract clip → (optional) classify → store
Update Processing Status ──────┤
        ↓                      └─ no animal → mark empty → delete after holding period
Researcher Accesses Web Interface
        ↓
Search & Filter Observations
        ↓
Retrieve & View Clips
```

Each pipeline stage (ingest, detect, extract, classify, store, retrieve) can be developed and tested independently. Failed jobs are logged and retried.

**Tradeoff:** processing is done in batches rather than in real time, when compute and storage are available.

## Tech Stack

| Component | Technology | Priority |
|---|---|---|
| Video Ingestion | Python | High |
| Video Processing | OpenCV | High |
| Animal Detection | Pretrained detector (MegaDetector or YOLO-family) | High |
| Animal Classification | Pretrained camera-trap classifier | Low (stretch) |
| Database | SQLite (PostgreSQL as upgrade path) | High |
| User Interface | Browser-based web application | High |
| Media Storage | External drive | Medium |

> The stack above reflects our current proposal and may change as development progresses. *(TODO: update with the final framework choices, e.g., Flask/FastAPI, frontend framework.)*

## Data Architecture

Data is stored in two separate layers:

1. **Media files** (raw videos, extracted clips, thumbnails) live on the external drive in a folder structure organized by station and date.
2. **Metadata** lives in a SQL database: stations, videos and processing status, detections, clips, species labels with confidence scores, and user accounts.

The database stores a **file path** for each media item, not the media itself. This keeps it small and fast, and means a search by species, date, or time of day is a database query rather than a file scan.

**Planned data model:** `SmartStation` → `VideoFile` → `Detection` → `Clip` → (optional) `Species`, plus `User`.

## Planned Repository Structure

Package layout is a proposal and will be refined as development progresses.

```
smart-wildlife-tracker/
├── ingestion/     # receive and register incoming videos
├── processing/    # detection, clip extraction, classification
├── storage/       # file management, database access, retention policy
├── web/           # web application (depends on storage, not processing)
├── auth/          # login and role-based access
├── docs/          # project report, diagrams, prototypes
├── tests/
└── README.md
```

*(TODO: adjust to match the actual folder layout in the repo.)*

## Getting Started

> *(TODO: fill in as implementation lands. Placeholders below.)*

### Prerequisites

- Python 3.x *(confirm version)*
- OpenCV
- SQLite
- *(add any other dependencies)*

### Installation

```bash
# Clone the repository
git clone https://github.com/Balamey/smart-wildlife-tracker.git
cd smart-wildlife-tracker

# Create and activate a virtual environment
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt
```

### Running

```bash
# TODO: add commands to start ingestion, processing, and the web app
```

### Testing

```bash
# TODO: add test command, e.g., pytest
```

## Success Metrics

| Metric | Target |
|---|---|
| Detection recall | ≥ 90% of manually labeled animal sightings |
| Detection precision | ≥ 85% of positive detections contain animals |
| Storage reduction | ≥ 50% on a representative dataset |
| Processing efficiency | At or faster than recorded video duration |
| Retrieval performance | Search results in under 2 seconds under normal load |
| Reliability | Failed jobs are logged and can be retried |
| Security | Sensitive footage and admin functions restricted to authorized users |
| Documentation | Installation, operation, and maintenance instructions provided |

We will build a small, manually labeled evaluation set from SMART Station footage to measure recall and precision. When tuning thresholds, we favor **recall**, since missing an animal is worse than keeping some empty footage.

## Sprint 1 Status

*(TODO: check off what's actually done and edit to match your deliverable.)*

- [x] Problem definition and stakeholder analysis
- [x] User stories and requirements (functional and non-functional)
- [x] System models (class, package, sequence, and activity diagrams planned)
- [x] Architecture and data design
- [x] Lo-fi dashboard prototypes
- [x] Jira board and GitHub repository set up
- [ ] Video ingestion prototype
- [ ] OpenCV frame extraction / motion detection proof of concept
- [ ] Database schema (SQLite) created
- [ ] Basic web app skeleton

## Roadmap

| Phase | Focus |
|---|---|
| **Sprint 1** | Requirements, design, architecture, repo and project setup |
| **Next semester** | Animal detection (MegaDetector / YOLO) with OpenCV, clip extraction, database, web library and dashboard |
| **Stretch** | Species classification with "Unknown" fallback, night (infrared) evaluation, fine-tuning for Ugandan species |
| **Exploratory** | Individual re-identification |

## Ethical and Accessibility Considerations

**Ethical**

- **Privacy:** protect individuals unintentionally captured in wildlife footage.
- **Data security:** prevent unauthorized access to footage and metadata; use secure communication between the Smart Station and base station.
- **Wildlife protection:** protect sensitive animal locations and minimize habitat disturbance.

**Accessibility**

- Descriptive metadata and text summaries of wildlife activity.
- Support for different technical expertise levels, devices, screen sizes, and browsers.
- Thumbnails load first and video loads on demand, to support low-bandwidth remote sites.

## Use of AI

**So far:** minimal. AI was used for high-level planning support and to help visualize lo-fi dashboard prototypes.

**Planned:** pretrained models for animal detection (core), species classification (stretch), and possibly re-identification (exploratory). See the project report for details.

## Team

| Name | Role |
|---|---|
| Brett Lamey | *(TODO)* |
| Tobin Bolcer | *(TODO)* |
| Richard Ngo | *(TODO)* |

**Client:** Prof. Keith MacDonald, University of San Diego
**Course Instructor:** Prof. Charles Wolfe, CS Capstone Design 2026-27

## Project Links

- **GitHub:** https://github.com/Balamey/smart-wildlife-tracker
- **Jira:** [SMART Wildlife Team board](https://smart-wildlife-team-wkdovbw2.atlassian.net/jira/software/projects/C4SWT/summary)
- **Project Report:** https://docs.google.com/document/d/1XfEgwDFKA8Ht8xr2mbMbN-qbb_bGR-NtpCGpMvTTc7A/edit?usp=sharing

## License
No specific license has been discussed with the team, sponsor, and advisor at this time.

