# Day 2 — Improve SDLC with DevOps

## Introduction to DevOps Day 2

## Introduction to DevOps Day 2

In this lesson, we learn about the **Software Development Life Cycle (SDLC)** and how DevOps helps improve the software delivery process.

The goal is to understand how software moves from **planning and design to building, testing, and deployment**, and where DevOps fits into this process.

In this lesson, we learn:

- What SDLC is
- The main phases of SDLC
- How an e-commerce example follows the SDLC process
- What happens during planning and design
- How building, testing, and deployment work
- How DevOps improves these phases through automation
- The main SDLC points to remember for interviews

**SDLC (Software Development Life Cycle)** is a standard process followed by the software industry to design, develop, and test software.

Understanding SDLC is important for everyone working in software or IT, including:

- Developers
- Testers
- DevOps Engineers
- Other engineers involved in software development

The main goal of SDLC is to **deliver a high-quality product**.

Without testing, an application may be developed and delivered to customers without knowing whether it works correctly. Each phase is therefore important to maintain quality. 

---

## Understanding SDLC

SDLC is a standard process followed by the software industry to design, develop, test, and deliver software.

The high-level SDLC process includes:

**Planning & Requirements → Defining → Designing → Building → Testing → Deployment**

The process is repeated when an organization wants to introduce a new feature or make changes to an existing application. 

---

## E-commerce Example

To understand SDLC practically, let's uses an example of an e-commerce website called **example.com**.

Imagine the organization wants to introduce a new **kids clothing catalog**.

Before developing the feature, the organization needs to go through the SDLC process:

**Planning → Requirements → Design → Build → Test → Deploy**

This same standard process can be followed when developing new features in different organizations.  

---

## Planning and Design Phases

### Planning and Requirements

The organization first needs to understand what customers actually need.

A business analyst or product owner can collect customer feedback and requirements.

For example, before launching a kids clothing section, the organization may determine:

- Whether customers are interested in the feature
- Which age groups are important
- What type of products customers need

If customers are not interested, the organization can stop the idea before spending resources on development.

The requirements are documented in a **Software Requirement Specification (SRS)** document. 

### Designing

After requirements are defined, the application is designed.

Two important design documents are:

**High-Level Design (HLD)**

HLD describes the overall architecture, including areas such as:

- Scalability
- Availability
- Database
- Application replicas

**Low-Level Design (LLD)**

LLD goes into more technical detail, such as:

- Functions
- Modules
- Database calls
- Arguments
- Responses

HLD focuses on the overall system, while LLD focuses on detailed implementation. 

---

## Building, Testing, and Deployment

These are the three main phases where a **DevOps Engineer has a major focus**.

### Building

After the requirements and design are ready, developers start writing the application code.

The code is stored in a common source code repository such as **Git**.

Developers can create pull requests so that other team members can review the code before it is added to the repository. 

### Testing

After the application is built, it needs to be tested.

The application can be deployed to a server, where the **QE/QA team** tests it to make sure it works correctly. 

### Deployment

After testing is completed, the application is deployed to the **production environment**.

This is where the application is finally delivered to the customer. 

---

## DevOps Role in Automation

This is where DevOps comes into the SDLC.

The main goal of DevOps is to **improve organizational efficiency and make the software delivery process faster**.

A DevOps Engineer primarily focuses on automating:

**Building → Testing → Deployment**

Instead of performing these activities manually, DevOps engineers create automation scripts and processes that reduce manual intervention and save time.

The DevOps Engineer does not necessarily write the application code or manually perform all testing. The main responsibility is to **automate and improve the process**. 

A DevOps Engineer should also think about whether a tool actually improves the organization's efficiency.

For example, tools such as **Terraform** or **Ansible** should be selected based on the organization's requirements rather than simply because they are popular in the community. 

---

## Conclusion and Q&A

SDLC is a standard process used by software organizations to build and deliver high-quality applications.

The important phases are:

**Planning → Requirements → Design → Build → Test → Deployment**

As a DevOps Engineer, the primary focus is on:

**Building → Testing → Deployment**

DevOps improves these phases mainly through **automation**, reducing manual work and improving organizational efficiency.

### Interview Takeaway

If asked about the main SDLC areas where DevOps focuses, remember:

> **Building, Testing, and Deployment**

The DevOps Engineer primarily works on automating and improving these phases.

SDLC concepts apply whether an organization is working in the **cloud or on-premises**. 
