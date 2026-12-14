# 2. Cohesion and Coherence: Make the Logic Visible

A document can contain grammatically correct sentences and still be difficult to understand. Effective communication requires both **cohesion** and **coherence**.

***Cohesion*** refers to **the connections** between words, sentences, and paragraphs that create continuity and flow.

***Coherence*** refers to **the overall logical organization** of information. A coherent document communicates a clear, consistent idea that readers can follow.

Both are essential to technical writing.

## 2.1 Cohesion: Connect ideas clearly

Cohesion ensures that sentences and paragraphs work together rather than function as isolated statements. In technical documentation, readers should not have to infer the relationship between concepts, actions, requirements, or outcomes.

### 2.1.1 Use consistent terminology

Although varying word choice may be encouraged in other forms of writing, unnecessary variation in technical documentation can introduce ambiguity. Use the same term when referring to the same component, process, or concept. 

### 2.1.2 Establish clear connections between ideas

* Use transitional words and phrases to communicate relationships between ideas, such as cause and effect, sequence, contrast, and conditions.  
* Connect new information to concepts that have already been introduced.  
* Ensure that pronouns such as it, this, and they have clear antecedents.  
* Repeat key terminology when necessary to reinforce connections.  
* Use parallel grammatical structures when presenting related information.  
* Avoid abrupt shifts between topics.

### 2.1.3 Maintain continuity between paragraphs

Each paragraph should develop a central idea and connect logically to the preceding paragraph. When introducing a new concept, establish its relationship to the information already presented.

| BAD EXAMPLE | GOOD EXAMPLE |
| :---- | :---- |
| **Data transfer<br><br>The device sends data to the workstation. The software creates a CSV file. It is copied to the shared drive.** | Data transfer<br><br>The device sends data to the workstation. The workstation software saves the data as a CSV file. The software then copies the CSV file to the shared drive. |

**Figure 4\. Data transfer: comparison of less effective and improved documentation.**

| The guiding principle:  Readers should spend their time understanding the technical content, not deciphering the relationships between ideas. |
| :---: |

### 2.1.4 Maintain continuity through repetition

Repetition is not necessarily a weakness in technical writing. Repeating important terminology and keeping established subjects in consistent positions help readers follow complex explanations. For example:

| *Less effective:*<br>"The processor receives the instruction. Following validation, execution begins. The resulting output is then transferred to memory." <br>*More cohesive:*<br>"The processor receives the instruction and validates it before execution. The processor then transfers the resulting output to memory." |
| :---- |

The second version maintains a consistent subject, making the sequence easier to follow. In actual technical documentation, the subject and sequence must, of course, reflect the verified system behavior.

### 2.1.5 Use transitions to establish relationships

Transitions help readers understand how one idea relates to another. They can signal addition, contrast, cause and effect, sequence, or an example.

**Table 1\. Transition words by relationship**

| Relationship | Examples |
| :---- | :---- |
| **Addition** | also, in addition, furthermore |
| **Cause and effect** | because, therefore, as a result |
| **Sequence** | first, next, subsequently, finally |
| **Contrast** | however, in contrast, although |
| **Example** | for example, specifically, namely |
| **Summary** | in summary, to conclude |

Transitions should clarify relationships that already exist in the information. They should not imply a causal relationship or logical connection that the evidence does not support.

### 2.1.6 Move from old information to new

Readers generally process information more easily when a sentence begins with something familiar and then introduces something new. Consider:

| *Less effective:*<br>"Following the validation of the incoming instruction, the processor initiates execution." <br>*More effective, when the context has already established the processor:*<br>"The processor validates the incoming instruction before initiating execution." |
| :---- |

The second sentence introduces the processor as the subject and presents the process in a more direct sequence.

This principle is particularly useful when explaining complex systems involving multiple components, dependencies, and processes.

## 2.2 Coherence: Organize ideas logically

Coherence ensures that information contributes to a clear, unified message. While cohesion connects individual sentences and paragraphs, coherence establishes the document’s overall logic.

Technical documentation should present information in an order that reflects the reader's needs, the relationships between concepts, and dependencies between tasks.

### 2.2.1 Establish a logical sequence

Choose an organizational structure appropriate to the document's purpose. Common approaches include chronological order, general to specific, cause and effect, and problem and solution.

### 2.2.2 Maintain a clear focus

* Present background information before introducing complex concepts.  
* Establish prerequisites before presenting instructions.  
* Present information in the order in which it is needed.  
* Ensure each paragraph develops a central idea.  
* Group related concepts, requirements, and instructions together.  
* Avoid unnecessary repetition, contradictions, and unrelated information.  
* Ensure conclusions are supported by the information presented.

### 2.2.3 Build coherent paragraphs

Each paragraph should communicate a central idea. Avoid combining unrelated concepts simply because they concern the same general subject.

A useful structure is:

1. Introduce the main point.  
2. Explain or develop that point.  
3. Provide supporting details, evidence, or examples.  
4. Connect the information to the next idea.

| *Example*:<br>Regular equipment calibration is essential to maintaining the accuracy of manufacturing processes. Over time, measuring instruments may deviate from their intended performance specifications, resulting in inaccurate measurements. For example, an improperly calibrated temperature sensor may provide readings that do not reflect actual operating conditions, potentially compromising product quality. To minimize this risk, manufacturers should establish documented calibration procedures and schedules. <br>Do you see how this paragraph follows this structure?<br>*(1) Introduce the main point*<br>Regular equipment calibration is essential to maintaining the accuracy of manufacturing processes. <br>*(2) Explain or develop that point.*<br>Over time, measuring instruments may deviate from their intended performance specifications, resulting in inaccurate measurements. <br>*(3) Provide supporting details, evidence, or examples.*<br>For example, an improperly calibrated temperature sensor may provide readings that do not reflect actual operating conditions, potentially compromising product quality. <br>*(4) Connect the information to the next idea.*<br>To minimize this risk, manufacturers should establish documented calibration procedures and schedules. |
| :---- |

### 2.2.4 Consider the reader’s perspective

Do not assume that readers possess the same knowledge as the author. Introduce concepts before referencing them and provide sufficient context for readers to understand how individual pieces of information contribute to the document's overall purpose.

| BAD EXAMPLE | GOOD EXAMPLE |
| :---- | :---- |
| **Software installation<br><br>Verify that the application opens. Check operating system compatibility. Run the installer.** | Software installation<br><br>Check operating system compatibility. Run the installer. Verify that the application opens. |

**Figure 5\. Software installation: comparison of less effective and improved documentation.**

| The guiding principle:  Cohesion makes ideas connect; coherence makes those connections meaningful. |
| :---: |

---

[Previous](01-structure.md) · [Contents](README.md) · [Next](03-concision.md)
