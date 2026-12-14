# 7. Technical Specifications and Design Documents: Make Requirements Verifiable

Technical specifications and design documents serve a different purpose from general explanatory writing. They must communicate not only what a system does, but also how it is intended to operate, what constraints apply, and why particular decisions were made.

Ambiguity in these documents can create misunderstandings that extend into development, implementation, testing, and maintenance.

## 7.1 Write requirements clearly

A useful technical requirement should communicate:

* What component or system is being described.  
* What it must do.  
* Under what conditions it must do it.  
* What constraints or limitations apply.  
* How compliance with the requirement can be verified.

For example:

| *Less effective:*<br>"The system should respond quickly to incoming requests." <br>*More precise:*<br>"The system shall respond to incoming requests within \[verified time threshold\] under \[defined operating conditions\]." |
| :---- |

The second example provides a structure for a measurable requirement. The threshold and operating conditions must be established by the responsible technical team.

## 7.2 Document design decisions

A design document should communicate more than the final decision. It should preserve the reasoning behind that decision.

Where appropriate, document:

* The problem being addressed.  
* The requirements and constraints.  
* The alternatives considered.  
* The rationale for the selected approach.  
* Relevant trade-offs.  
* Known limitations and dependencies.

This information helps future readers understand not only what was implemented, but why.

## 7.3 Identify dependencies and assumptions

Technical systems rarely operate in isolation. Documents should identify relevant dependencies, environmental conditions, interfaces, and assumptions.

If a design depends on another component or process, make that relationship explicit.

## 7.4 Separate description from interpretation

Clearly distinguish between describing how a system currently operates, documenting how it is intended to operate, and recommending how it should operate.

These are different types of statements and should not be treated interchangeably.

## 7.5 Maintain document integrity

Verify document identifiers, titles, revisions, cross-references, reference lists, figure and table numbering, and traceability between requirements and verification methods. Flag conflicting requirements and missing references; do not guess the intended correction.

## 7.6 Write for the document type

**Table 5\. Document types and purposes**

| Document type | Primary purpose |
| :---- | :---- |
| **Technical specification** | Establish verifiable requirements |
| **Design document** | Explain architecture and design decisions |
| **Standard operating procedure** | Standardize a process |
| **Work instruction** | Explain how to perform a task |
| **Test protocol** | Establish verification methods and acceptance criteria |
| **Technical report** | Communicate findings and evidence |
| **API documentation** | Explain interfaces and their use |
| **Release notes** | Communicate changes and implications |

---

[Previous](06-precision-and-accuracy.md) · [Contents](README.md) · [Next](08-ai-assisted-writing.md)
