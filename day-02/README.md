Absolutely. Here is the **Day 2 README**, following the exact format we established for Day 1: AV's chapter/topic flow, with the **crux of his teaching**, not the full transcript. 

# Day 2 — Improve SDLC with DevOps

## Introduction to SDLC

**SDLC (Software Development Life Cycle)** is a standard process followed by the software industry to design, develop, and test software.

Understanding SDLC is important for everyone working in software or IT, including:

- Developers
- Testers
- DevOps Engineers
- Other engineers involved in software development

Organizations follow standards and processes to build and deliver software. At a high level, SDLC includes **design, development, and testing**, along with other phases.

The main goal of SDLC is to **deliver a high-quality product**.

Without testing, an application may be developed and delivered to customers without knowing whether it works correctly. Each phase is therefore important to maintain quality. 

---

## SDLC Phases

To understand SDLC practically, AV uses an example organization called **example.com**, an e-commerce website.

The high-level SDLC process includes:

**Planning & Requirements → Defining → Designing → Building → Testing → Deployment**

The process is shown as a cycle because when an organization wants to introduce a new feature, it goes through these phases again. 

For example, imagine example.com wants to introduce a **kids clothing catalog**.

The organization must go through the SDLC process before delivering this new feature to customers.

---

## Planning and Requirements

Planning and requirements are one of the most important starting points of SDLC.

The organization first needs to understand:

- What the customers need
- Whether customers are interested in the proposed feature
- What specific requirements the feature should have

For example, before launching a kids clothing section, the organization can collect customer feedback to understand whether there is enough interest.

It can also identify specific requirements, such as whether customers are interested in clothing for children aged **1–4** or **6–12**.

If customer research shows that there is no real demand, the organization can stop the idea at this stage instead of spending resources developing it.

The collected requirements can then be documented in a **Software Requirement Specification (SRS)** document. 

---

## Defining and Designing

After requirements are gathered and documented, the organization moves to the defining and designing stages.

### High-Level Design (HLD)

The **High-Level Design (HLD)** describes the overall design of the system.

It can include decisions such as:

- Scalability
- High availability
- Database selection
- Number of application replicas
- Overall system architecture

For example, the kids catalog should be designed to handle increased traffic during periods such as Christmas.

### Low-Level Design (LLD)

The **Low-Level Design (LLD)** goes into more technical detail.

It can define:

- Specific functions
- Application modules
- Database interactions
- Function calls
- Arguments and responses

The HLD gives the overall design, while the LLD describes the lower-level technical details of how the system will work.

---

## Building, Testing, and Deployment

These are the three phases where a **DevOps Engineer has a major area of focus**.

### 1. Building

Once requirements and design documents are ready, developers start building the application.

Developers write the code and store it in a source code repository.

AV uses **Git** as an example of a source code repository.

The code can be reviewed by other team members through a pull request before being pushed to the repository.

### 2. Testing

After development, the application needs to be tested.

The application from the source code repository is deployed to a server where the **QE (Quality Engineering/Quality Assurance) team** tests the software.

The purpose is to make sure the application works correctly and meets the required quality.

### 3. Deployment

After testing, the application is moved toward **production**.

The production environment is where the application is ultimately delivered to the customer.

---

## How DevOps Improves SDLC

Now the important question is:

**Where does DevOps come into the SDLC?**

DevOps focuses on **improving organizational efficiency**.

A DevOps Engineer helps speed up the SDLC process by **automating the building, testing, and deployment phases**.

Instead of manually performing these processes, automation reduces manual intervention and helps deliver applications faster.

The primary DevOps focus in SDLC is therefore:

**Build → Test → Deploy**

The DevOps Engineer does not necessarily develop or test the application personally. Instead, the focus is on creating automation so these processes can happen efficiently and with less manual intervention.

---

## DevOps Engineer's Focus

A DevOps Engineer should think about **how a technology can improve the organization's efficiency**, rather than using a tool simply because it is popular.

For example, Terraform may be widely used in the DevOps community, but that does not automatically mean it is the right choice for every organization.

A DevOps Engineer should evaluate whether a tool actually fits the organization's requirements.

The important mindset is:

> **Don't use a tool just because everyone else is using it. Use it when it improves your organization's efficiency.**

This applies to tools such as Terraform, Ansible, and other technologies.

---

## SDLC Models

SDLC can be implemented using different project management models, including:

- **Waterfall**
- **Iterative**
- **Agile**

AV briefly discusses Agile at a high level.

In an **Agile** approach, work is divided into smaller chunks called **sprints**.

Instead of waiting for everything to be completed before starting the entire process, a smaller piece of work can go through the SDLC cycle, followed by the next piece.

The detailed project-management concepts are outside the main focus of this lesson.

---

## Interview Takeaway

If asked about SDLC in an interview, remember:

**SDLC is a standard process used to design, develop, test, and deliver high-quality software.**

As a DevOps Engineer, the primary focus is on:

**Building → Testing → Deployment**

The DevOps Engineer works to **automate these phases, reduce manual intervention, and improve the efficiency of software delivery**.

---

## Key Takeaways

- **SDLC** stands for Software Development Life Cycle.
- SDLC is a standard process followed across the software industry.
- Its goal is to deliver **high-quality software**.
- Major phases include planning, requirements, defining, designing, building, testing, and deployment.
- **HLD** describes the overall system design.
- **LLD** describes detailed technical design.
- Developers build the application.
- QE/QA teams test the application.
- DevOps primarily focuses on **automating build, testing, and deployment**.
- Automation reduces manual intervention and improves efficiency.
- A DevOps Engineer should choose tools based on the organization's needs, not simply because they are popular.
- SDLC can follow models such as **Waterfall, Iterative, and Agile**.

This is the **Day 2 crux** — detailed enough to actually learn from, but nowhere near the size of the original 10-page transcript. Day-2 \_ Improve SDLC with DevOps \_ Free DevOps Course \_ 45 days \_ #devopscourse #learning.pdf
