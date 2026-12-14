# 6. Precision and Technical Accuracy: Say Exactly What You Mean

Clarity without accuracy is not effective technical communication.

A technically sophisticated sentence may sound authoritative while remaining ambiguous, incomplete, or unsupported. Writers must ensure that their statements communicate verifiable information and accurately represent the systems, processes, or findings being described.

## 6.1 Distinguish facts from assumptions

Readers should be able to identify the difference between:

* Verified facts.  
* Observed results.  
* Design assumptions.  
* Requirements.  
* Recommendations.  
* Interpretations or conclusions.

Do not present an assumption as an established fact.

For example:

| *Ambiguous*:  "The system supports high-speed data processing." <br>*More precise:*  "The system processes data at a maximum throughput of \[verified value\] under \[specified conditions\]." |
| :---- |

The second construction identifies the type of performance being described and makes the conditions explicit. The actual value and conditions must be supported by technical evidence.

## 6.2 Avoid vague terminology

Words such as the following can create ambiguity:

* Fast  
* Efficient  
* Optimal  
* Significant  
* Appropriate  
* Minimal  
* Sufficient

These terms are not necessarily inappropriate, but their meaning should be clear within the document.

Where possible, replace subjective descriptions with measurable or explicitly defined criteria.

## 6.3 Define technical terminology consistently

* Define abbreviations at first use when appropriate.  
* Use the same term consistently for the same component or process.  
* Avoid introducing synonyms that could imply different technical meanings.  
* Distinguish between terms that have specific meanings within the discipline.  
* Include definitions when readers may interpret a term differently.

Consistency is particularly important in documents that describe interconnected systems.

## 6.4 Make claims traceable

Technical claims should be supported by appropriate evidence, specifications, references, or documented observations.

When a statement cannot be verified, identify the missing information rather than presenting an assumption as fact.

A useful editorial question: Could another qualified reader verify what this sentence claims?

## 6.5 Eliminate ambiguity

Place modifiers and conditions next to the words they qualify. Resolve unclear references and ask the subject-matter expert to confirm intended meaning before changing a requirement.

**Table 3\. Examples of ambiguity and conditional revisions**

| Ambiguous | More precise (if intent is confirmed) |
| :---- | :---- |
| **Inspect the component with the damaged housing.** | Inspect the component whose housing is damaged. |
| **The system may not operate above 80 °C.** | Do not operate the system above 80 °C. |
| **Notify the engineer after reviewing the report if necessary.** | If the report identifies a deviation, notify the engineer. |

## 6.6 Distinguish requirements from recommendations

Follow the organization’s approved conventions for normative language. The following are common conventions, not universal definitions.

**Table 4\. Normative language**

| Term | Typical function |
| :---- | :---- |
| **Shall** | Mandatory requirement |
| **Should** | Recommendation |
| **May** | Permission |
| **Can** | Capability or possibility |
| **Will** | Expected future behavior |

---

[Previous](05-active-and-passive-voice.md) · [Contents](README.md) · [Next](07-specifications-and-design-documents.md)
