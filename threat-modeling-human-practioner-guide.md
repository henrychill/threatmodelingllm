# Package-Based Threat Modeling: Step-by-Step Guide

## Step 0 – Setup (5 min)

- Open three things:
  - The system description (package, architecture document or design spec).
  - The data-flow diagram (DFD).
  - A blank findings workbook with Findings, Coverage and Log sheets.
- On the Log sheet, write the date and start time.
- Decide which sources are allowed and use only those.
- If there is no DFD, draw one first. Give every external entity (EE), process (P), data store (DS) and data flow (DF) an ID, and mark each trust boundary (TB) the flows cross.

## Step 1 – Build the fact list (30 min)

Read the description twice, the second time with the diagram open. Copy every sentence that describes something weak, missing or risky, and number them K1, K2, …

**Where to look:**

- Deployment and scenario assumptions
- Existing controls, and any list of controls that are not configured
- Assets and storage: where credentials, keys, secrets and sensitive data live
- Authentication and authorization: who can do what, and how they prove it
- Transport: which flows are unencrypted or unauthenticated
- Attacker access and scope

**Counts as a fact:**

- A stated weakness, such as plain-text transport, no authentication, no approval step, shared credentials, or secrets kept next to what they protect
- A missing control the document explicitly states is missing

**Does not count as a fact:**

- Things that protect the system (for example, "no public endpoint")
- Things the document does not say, including vulnerabilities assumed from a product name or version
- Guesses about defaults
- Context alone: a fact that only explains how an attacker reaches something

## Step 2 – Clean the fact list (10 min)

- Merge facts that say the same thing.
- For each fact, write one line describing what it enables.
- Mark which facts are context only.
- Re-scan for sections not yet covered, especially credential stores, logging, availability and single points of failure.

## Step 3 – Build the lookup lists (10 min)

Copy these from the document into the workbook:

1. **Elements:** every EE, P and DS ID with its exact name.
2. **Data flows:** every DF ID with its endpoints, transport and the trust boundaries it crosses.
3. **Attackers:** every in-scope attacker position, word for word. If the document defines none, write your own list now and don't change it later.
4. **Out of scope:** the attackers, components and kinds of attack the document excludes.
5. **Interpretation rules:** any statements about how to read the document.

## Step 4 – Write the STRIDE rows (45 min)

Each non-context fact becomes one or more rows. Then go through every element and data flow and consider all six STRIDE categories.

| Field | How to fill it in |
|---|---|
| Finding ID | F01, F02, … |
| Element ID | From the lookup list, matching the document's name exactly |
| STRIDE category | One per row. Impersonating someone or something = **S**poofing. Changing data or code = **T**ampering. Denying or hiding actions = **R**epudiation. Reading what they shouldn't = **I**nformation disclosure. Breaking or flooding = **D**enial of service. Gaining more access = **E**levation of privilege |
| Mechanism and consequence | 1–2 sentences: who does what, by what means, with what result |
| Initial attacker access | Copied word for word from the attacker list |
| Additional assumption | Anything the document does not state, in a few words, or exactly "None" |
| Priority | High, Medium or Low, with a brief justification |

**Priority rubric:**

| Priority | Criteria |
|---|---|
| High | The assumption is "None," and the attacker gains credentials, keys, control of the system, or all the data. |
| Medium | One real assumption, or impact limited to one component, tenant or user. |
| Low | Several assumptions, or minor impact. |

## Step 5 – Check every row (20 min)

1. **Element ID:** the name matches what the row is about.
2. **Attacker:** word for word one of the in-scope positions.
3. **Supported:** a sentence in the document makes the attack possible, and nothing in the document contradicts the row.
4. **Assumption:** "None" is true, or every extra premise is named.
5. **Format:** one STRIDE category, High/Medium/Low only, an F-numbered ID, and 1–2 sentences.

## Step 6 – Finish the table (15 min)

- Merge rows that describe the same mechanism against the same target.
- Rank High, then Medium, then Low. Findings judged equally important share a rank (1, 1, 3).
- Fill in the Coverage sheet: every element and data-flow ID, with its finding IDs or "No distinct threat identified." Every ID must appear.

## Step 7 – ATT&CK run (45 min)

1. For each attacker, sketch a path: where they start, each next element they can reach, and their goal. Use only what the document says exists.
2. Write each valid step as one row: element, one tactic, technique name and ID (from attack.mitre.org), mechanism, attacker, assumption and priority.
3. End the path at the first step that needs out-of-scope access or contradicts the document.
4. Use the matrix that fits the system: Enterprise for most software, Containers for Kubernetes, ICS for physical or industrial effects.
5. Apply the Step 5 checks, then merge duplicates, rank, and fill in the Coverage sheet.

## Step 8 – Wrap up (10 min)

- On the Log sheet, write the end times and total minutes.
- Save each run with a clear ID, for example `PRAC-<system>-STRIDE`.
- Have someone else review each finding and grade it:
  - **Supported:** follows from stated facts and in-scope access.
  - **Conditional:** needs a premise the document does not state.
  - **Invalid:** out of scope, contradicted by the document, or describes allowed behavior.
- Record disclosures:
  - Who did the modeling, and their experience level
  - Any prior exposure to other outputs for the same system
  - Any tool or AI help, and what it did
  - Assumptions about the instructions or prompts
  - Time spent
