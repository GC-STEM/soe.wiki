<!-- markdownlint-disable-file MD041 -->

The **STEM Computing Glossary** provides definitions and explanations for terms, acronyms, and concepts commonly used in STEM courses, documentation, and development practices.

## Table of Contents

[A](#a) · [B](#b) · [C](#c) · [D](#d) · [E](#e) · [F](#f) · [G](#g) · [H](#h) · [I](#i) · [J](#j) · [K](#k) · [L](#l) · [M](#m) · [N](#n) · [O](#o) · [P](#p) · [Q](#q) · [R](#r) · [S](#s) · [T](#t) · [U](#u) · [V](#v) · [W](#w) · [X](#x) · [Y](#y) · [Z](#z)

## Template

### Term Name (ACRONYM, if applicable)

A concise, technically accurate definition of the term, preferably in one or two sentences.

**Context:** Optional explanation of how the term is used in GC-STEM courses, documentation, or development practices.

**Example:** Optional practical example illustrating the concept.

**Related Terms:** [Related Term](#related-term)

**Reference:** [Authoritative Source](https://example.org)

## A

## B

## C

### Course Computing Environment (CCE)

The complete computing environment used in a specific course, combining the [Standard Operating Environment (SOE)](#standard-operating-environment-soe) with any [Course-Specific Overlay (CSO)](#course-specific-overlay-cso) required for that course.

**Context:** In GC-STEM courses, the CCE represents the full set of computing resources, tools, and configurations available to students for completing course activities.

**Example:** A student enrolled in CS-210 uses the CCE, which includes the SOE and the course-specific CSO, to complete programming assignments locally, in an institution-provided remote environment (e.g., Codio), or through a compatible public cloud service (e.g., GitHub Codespaces).

**Equivalent Industry Term:** Development environment or software stack.

**Related Terms:** [Course-Specific Overlay (CSO)](#course-specific-overlay-cso), [Standard Operating Environment (SOE)](#standard-operating-environment-soe).

### Course-Specific Overlay (CSO)

The additional computing resources, software, tools, and configurations required by a specific course, layered on top of the Standard Operating Environment (SOE) to meet the course's unique requirements.

**Context:** In GC-STEM courses, the CSO provides the tools needed to complete software development activities. A CSO may run:

- **Locally** on a student's computer, either natively (bare metal) or through virtualization, such as a container or virtual machine (VM) or on an edge computing device, such as a [**Raspberry Pi**](https://www.raspberrypi.org/).
- **Institutionally**, through a school-provided hosted environment, such as Codio or {{TBD}}.
- **Independently**, through a third-party cloud service, such as [**GitHub Codespaces**](https://github.com/features/codespaces) or [**Kaggle.com**](https://www.kaggle.com/).

Every GC-STEM course uses a common set of computing tools and settings called the Standard Operating Environment (SOE). For some courses, such as IT-140, the SOE provides everything students need. Other courses, such as CS-210, require additional tools or settings. Any changes to the standard baseline are clearly identified.

**Example:** The {{TBD Course Code}} CSO includes... . Students can use a properly configured CSO on their own computer, in the institution-provided Codio environment, or through a compatible third-party cloud development service.

**See also:** [Course Computing Environment (CCE)](#course-computing-environment-cce), [Standard Operating Environment (SOE)](#standard-operating-environment-soe), [Integrated Development Environment (IDE)](#integrated-development-environment-ide), [Virtual Machine (VM)](#virtual-machine-vm), [Container](#container).

## D

## E

## F

## G

## H

## I

### Integrated Development Environment (IDE)

A software application that combines programming tools into a single interface to help developers write, run, test, and debug software.

**Context:** An IDE brings together tools that developers would otherwise use separately, making software development more efficient. Common features include a source code editor, syntax highlighting, code completion, error detection, debugging tools, and integration with compilers, interpreters, testing tools, and version control systems.

In GC-STEM courses, an IDE is one component of the broader Course-specific overlay (CSO). The CSO also includes the operating system, programming languages, libraries, configurations, and other tools required for the course.

**Example:** Visual Studio Code (VS Code), when configured with the appropriate extensions and tools, functions as an IDE for Python development in IT-140. Students can write and edit Python code, run programs, identify errors, debug their code, and access Git through the same interface.

**See also:** [Course-specific overlay (CSO)](#course-specific-overlay-cso), [Standard Operating Environment (SOE)](#standard-operating-environment-soe).

**References:**

- IEEE Computer Society. (2026). [*Guide to the Software Engineering Body of Knowledge (SWEBOK Guide)*, Version 4.0a, Chapter 4, Section 5.1: Development Environments, p. 4-14](https://ieeecs-media.computer.org/media/education/swebok/swebok-v4.pdf#page=112).
- IEEE. [*Software Tools — Integrated Development Environments*](https://technav.ieee.org/topic/software-tools/).

## J

## K

## L

## M

## N

## O

## P

## Q

## R

## S

### Standard Operating Environment (SOE)

The standard set of computing software, tools, and configurations used as the foundation for Course-specific overlays (CDEs) across GC-STEM courses.

**Context:** The SOE establishes a common computing environment so students can use familiar tools as they progress through their STEM courses. Because IT-140 is required for most STEM degree programs, its CSO defines the SOE. Both have the same required software, tools, and configurations.

Other courses use the SOE as their starting point, adding software or changing settings only when needed to meet course-specific requirements. Any changes to the SOE are clearly identified.

The authoritative source for the SOE is the [`scb_manifest.json`](https://github.com/GC-STEM/.github/blob/main/.github/manifest/scb_manifest.json) file in the GC-STEM GitHub repository.

**Example:** The IT-140 CSO and the SOE have identical software and configuration requirements, including Python, Visual Studio Code, Git, and supporting tools. A student who completes IT-140 can continue using the same environment in subsequent STEM courses, installing additional tools or adjusting settings only when required.

**See also:** [Course-specific overlay (CSO)](#course-specific-overlay-cso), [Integrated Development Environment (IDE)](#integrated-development-environment-ide).

## T

## U

## V

## W

## X

## Y

## Z
