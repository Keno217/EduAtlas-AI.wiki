# Prospectus Report

**CIS 467 01**  
**1/25/2026**

---

## Team Schedule & Availability

The team will follow a Scrum-based development schedule.

**Weekly Sprint Meeting:** Friday, 3:30pm - 4:30pm  

**Sprint Duration:** 1 week  

**Daily Communication:** SMS / Email / Slack  

**Sprint Reviews & Retrospectives:** End of each sprint  

**Jira Updates:** Continuous, with tasks updated after each work session  

All team members commit to contributing a minimum of 6 hours per week and keeping Jira tasks up to date for accurate time tracking.

---

## Summary of Technical Strengths

**Kenan Velagic:**  
Strong in project management, Scrum methodology, Jira workflows, Git, Full-Stack Development, and Cloud. I’ve developed with plain HTML/CSS and Javascript moving the way up to React and the framework Next.Js. After working with this stack for almost half a year, I felt confident to learn a new stack where I am currently developing in Angular and ASP.NET. I currently host three websites, two of which are secured on AWS and the other one on Vercel. The entire architecture of a website I can do, from the cloud, to CI/CD, and full stack development. My ClassicNooks app uses everything a standard software engineering firm would use.

**Zander Barth:**  
Very flexible and always willing to learn. I’ve done some full-stack development, but mostly backend. I’m good with reading documentation and learning on the fly, which is what I did when I used wx Python to design functional UI elements during part of my internship. I’ve also worked with interfacing hardware with software through the use of Android Debug Bridge (ADB).

**Sidarth Sirimalla:**  
Communicative and open to ideas and willing to learn new skills. I have some experience in front-end developing, some experience in the python language. I have worked with kotlin in my application development class. During my internship I helped keep track and organize equipment information and documentation.

These complementary strengths allow the team to work efficiently while maintaining high software quality.

---

## Anticipated Technical Growth Areas

While the team brings strong foundational skills, the project requires growth in several technical areas:

**Kenan Velagic:**  
Machine Learning (Training an AI Model), Meta Glasses SDK Kit. I have no experience with machine learning, so it would be nice to know how that procedure goes. I would love to learn the right and wrong ways to train an AI, and how to successfully have it do what the client needs with certain constraints. I also wanna be able to know more about the buzzwords I hear from tech news articles whenever they speak of AI. Lastly, I’ve never programmed with the Meta Glasses as they are relatively new. It would be nice to learn how to use them and develop them.

**Zander Barth:**  
While I know some base level machine learning concepts, I have no practice in the field. I look forward to learning about ML and applying that to my programming knowledge. I have always wondered what training a model actually looked like, and how much computing power it uses. I also look forward to seeing how the Meta Glasses SDK works, and if it is similar to previous work I’ve done with ADB.

**Sidarth Sirimalla:**  
I do not have experience in Machine Learning, but always had an interest in training the models and AI. I have used the first generation of the meta glasses few times and this project will help me combine both and help train the new meta glasses to help professors in schools.

Each team member will actively research, implement, and document new techniques throughout the semester.

---

## Project Description

### Project Overview

The goal of this project is to train an AI Model to help educators make planners to teach class, integrating that into the Meta Glasses, and possibly even have an app hosting this. The system is intended to solve educators spending time creating lesson planners or even assignments by providing a highly trained AI model to generate it on the fly per the request by the educator. It will also include development for the meta glasses where if the educator has it on, it will provide tips to them as they teach the class. These tips will be when to move topics, tell the teacher how in depth to go, or if any student looks confused to reiterate over what was just said.

---

## Intended Features

a. Natural-language processing of educator text input to interpret lesson goals, subjects, grade level, and constraints  
b. AI-generated lesson planner creation to automatically produce structured lesson plans with objectives and timing  
c. Planner customization and refinement allowing educators to edit and adjust generated plans  
d. Voice input and audio processing via Meta Glasses for hands-free interaction during planning or teaching  
e. Integration with Meta Glasses to display lesson prompts, reminders, and instructional guidance  
f. Cloud-based AI model API connection to process inputs and generate instructional content  
g. Context-aware instructional suggestions based on lesson history and current teaching context  
h. Real-time instructional support during class including pacing and transition prompts  
i. Predictive task execution suggesting next instructional steps based on lesson flow  
j. User interface for predictive task selection allowing acceptance or modification of suggestions  
k. Collection of anonymized user interaction data to improve planner recommendations  
l. App-based lesson planning interface for creating, editing, and managing lesson planners (Optional)  
m. App reporting of lesson plans and usage data through dashboards and summaries (Optional)  
n. Two-way communication between the wearable device and application for real-time synchronization (Optional)

---

## Anticipated Platform & Tooling

a. Large language model (LLM) services for natural-language processing and instructional content generation  
b. Meta Wearables SDK for integration with smart glasses and real-time instructional cue delivery  
c. Python-based Pedagogical Context Layer for enforcing instructional and cognitive constraints  
d. Node.js backend services for system coordination and data flow management  
f. React framework for the instructional planning dashboard and optional app interface  
g. Optional cloud infrastructure (e.g., AWS) for hosting backend services and secure data storage  
h. Optional mobile bridge application for communication between smart glasses and backend services  
i. GitHub for version control and Jira for project management and time tracking

---

## Relevant Ethical Principals

1.1 Contribute to society and to human well-being, acknowledging that all people are stakeholders in computing.  
1.6 Respect Privacy  
2.1 Strive to achieve high quality in both the processes and products of professional work  
2.3 Know and respect existing rules pertaining to professional work  
2.9 Design and implement systems that are robustly and usably secure  
3.1 Ensure that the public good is the central concern during all professional computing work  
3.2 Articulate, encourage acceptance of, and evaluate fulfillment of social responsibilities by members of the organization or group  
3.5 Create opportunities for members of the organization or group to grow as professionals  
3.7 Recognize and take special care of systems that become integrated into the infrastructure of society  

---

# Feasibility Report

**Kenan Velagic**  
**Zander Barth**  
**Sidarth Sirimalla**

**Supervised By:** Boulbaba Abdeljaouad

---

## Table of Contents
1. [Overview](#overview)
2. [Languages](#languages)
3. [Libraries, SDKs, and APIs](#libraries-sdks-and-apis)
4. [Code Repository Organization](#code-repository-organization)
5. [System Organization](#system-organization)
6. [Development Environment](#development-environment)
7. [Non-Trivial Requirements](#non-trivial-requirements)
8. [Mockups (Conceptual)](#mockups-conceptual)
9. [Work Policies](#work-policies)
10. [Testing Strategy](#testing-strategy)
11. [Deliverables and Milestones](#deliverables-and-milestones)

---

## Overview

EduAtlas-AI is a project focused on developing an AI-assisted lesson planning and real-time instructional support system for educators. The system aims to reduce the time educators spend creating lesson plans and to provide contextual guidance during live instruction.

EduAtlas-AI integrates a cloud-based AI model with Meta smart glasses and an optional desktop or mobile application to deliver hands-free, context-aware teaching assistance.

The platform allows educators to generate lesson planners using natural language input, refine those planners through an interactive interface, and receive real-time pacing, transition, and instructional prompts while teaching. The feasibility of this project is evaluated in terms of available technologies, development effort, system integration complexity, and team expertise.

---

## Languages

The EduAtlas-AI system will utilize multiple programming languages aligned with each platform component:

- **Python**  
  Core language for AI orchestration, context enforcement, and data preprocessing. Backend services and API coordination using Flask or FastAPI (to be determined).

- **JavaScript / TypeScript (React)**  
  Electron-based frontend dashboard for lesson planning, editing, and analytics.

- **Optional Mobile Languages**  
  - Kotlin (Android)  
  - Swift (iOS)

- **Configuration & Scripting**  
  YAML, JSON, and Bash for cloud infrastructure, CI/CD, and automation.

---

## Libraries, SDKs, and APIs

### Large Language Model (LLM) Services
A trained AI model will be used for natural-language understanding, lesson generation, and instructional suggestion logic. These services enable rapid prototyping without training a model from scratch.

### Meta Wearables SDK
The Meta Wearables SDK will integrate EduAtlas-AI with Meta smart glasses, supporting voice input, heads-up display rendering, and real-time instructional cues during live teaching sessions.

### Frontend Frameworks
- **Electron + React**: Used for the lesson planning dashboard and optional application interface.

### Backend & Infrastructure
- **Python**: Manages API requests, user sessions, and service coordination.
- **Cloud Services (Optional – AWS)**: Hosting backend services, secure storage, authentication, and scaling.

### Supporting Tooling
- **GitHub**: Version control and collaboration.
- **Jira**: Sprint planning, issue tracking, and time management.

---

## Code Repository Organization

### Branching Strategy

The EduAtlas-AI repository will follow a structured Git workflow aligned with Scrum practices:

- `main`: Stable, production-ready code at the end of each sprint.
- `development`: Latest integrated features under active development.
- `feature/`: New functionality (planner generation, glasses integration, UI components).
- `bugfix/`: Fixes for identified defects.
- `documentation`: Project documentation, setup guides, and architectural references.

All merges into `main` require review and approval to maintain stability.

---

## System Organization

EduAtlas-AI follows a modular, service-oriented architecture:

### User Input Layer
- Text or voice input from educators via app or Meta glasses.

### AI Processing Layer
- Natural-language parsing of lesson goals, constraints, grade level, and subject.
- Pedagogical context enforcement for pacing and content depth.

### Backend Coordination Layer
- Python services manage requests, session state, and inter-component communication.

### Wearable Integration Layer
- Meta glasses receive real-time prompts, pacing cues, and instructional tips.

### Data & Feedback Layer
- Optional anonymized interaction data collection to improve future recommendations.

---

## Development Environment

Each team member will develop locally using standardized configuration files stored in the GitHub repository. Environments include:

- Local Python runtimes
- Cloud-based AI API credentials (development tier)
- Meta Wearables SDK emulators or test devices (as available)
- Shared environment configuration templates

CI/CD pipelines may be introduced to automate testing and deployment of backend services.

---

## Non-Trivial Requirements

### AI Instructional Accuracy
Ensuring pedagogically appropriate lesson plans and prompts requires careful prompt design, constraint layering, and iterative evaluation.

### Real-Time Wearable Feedback
Delivering timely, non-intrusive guidance via Meta glasses introduces latency, usability, and UX challenges during live instruction.

### Privacy & Ethics
The system must respect educator and student privacy. No personally identifiable student data will be stored.

### Cross-Platform Synchronization
Two-way communication between wearable devices and applications must remain consistent and low-latency.

---

## Mockups (Conceptual)

- **Lesson Planner Dashboard**: Text-based input with generated lesson outlines and editable sections.
- **Wearable Display**: Minimal prompts (pacing reminders, transitions, instructional tips).
- **Voice Interaction Flow**: Hands-free prompt requests and confirmations.

---

## Work Policies

The team will follow a Scrum-based workflow with weekly sprints:

- **Kenan Velagic**: System architecture, cloud integration, project management, and full-stack coordination.
- **Zander Barth**: Backend services, AI experimentation, and SDK integration research.
- **Sidarth Sirimalla**: Frontend development, usability considerations, and documentation support.

All members commit to a minimum of **6 hours per week** and consistent Jira updates.

---

## Testing Strategy

Testing will include:
- Code reviews for all pull requests
- Manual validation of AI-generated outputs
- Integration testing between backend services and wearable SDKs

Given the iterative Scrum schedule, emphasis is placed on incremental validation rather than heavy upfront testing.

---

## Deliverables and Milestones

### Sprint 1
- Define system architecture  
- Set up repositories and project skeleton  
- Research AI agents and workflows  

### Sprint 2
- Planner customization interface  
- Backend API integration  
- Initial Meta glasses SDK exploration  

### Sprint 3
- Wearable prompt delivery prototype  
- Voice input handling  
- Refined instructional logic  

### Sprint 4
- Usability improvements  
- Ethical and privacy review  
- Buffer for technical risk  

### Sprint 5
- Documentation  
- Final polishing and demonstrations  

### Sprint 6
- Final presentation  
- Project submission

---

## Project Wiki Link

[Link](https://github.com/Keno217/EduAtlas-AI/wiki/Wiki-Links)
