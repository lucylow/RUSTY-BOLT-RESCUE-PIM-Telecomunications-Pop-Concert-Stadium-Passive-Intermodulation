# RUSTY BOLT RESCUE : PIM-Telecomunications-Pop-Concert-Stadium-Passive-Intermodulation


![](https://github.com/lucylow/PIM-Telecomunications-Pop-Concert-Stadium-Passive-Intermodulation/blob/main/Rusty%20Bolt%20Rescue_%20Radio%20Academy.png?raw=true)


# ⚡ RUSTY BOLT RESCUE
## The Great PIM Mystery — An Interactive RF Engineering Adventure

![Project Status](https://img.shields.io/badge/status-development-blue)
![Platform](https://img.shields.io/badge/platform-web%20application-purple)
![Language](https://img.shields.io/badge/TypeScript-primary-blue)
![Learning](https://img.shields.io/badge/learning-RF%20engineering-cyan)
![License](https://img.shields.io/badge/license-TBD-lightgrey)

**Two signals. One mystery. A whole city depending on you.**

Rusty Bolt Rescue is an educational telecommunications engineering adventure that turns radio-frequency engineering into an interactive world of exploration, experimentation, investigation, and discovery.

Players become junior RF engineers investigating mysterious wireless network problems across stadiums, rooftops, entertainment districts, transportation systems, and fictional smart cities.

The central mystery is **Passive Intermodulation (PIM)**: unwanted signals that can be generated when multiple RF signals interact through nonlinear passive components or contacts.

But not every interference problem is PIM.

Players must learn to examine evidence, calculate frequencies, interpret spectrum analyzer traces, investigate physical infrastructure, test competing explanations, and document defensible engineering conclusions.

> This project aims to make the invisible world of radio-frequency engineering understandable, interactive, and fun.


![](https://github.com/lucylow/RUSTY-BOLT-RESCUE-PIM-Telecomunications-Pop-Concert-Stadium-Passive-Intermodulation/blob/main/7.png?raw=true)

![](https://github.com/lucylow/RUSTY-BOLT-RESCUE-PIM-Telecomunications-Pop-Concert-Stadium-Passive-Intermodulation/blob/main/3.png?raw=true)

---

# TABLE OF CONTENTS

1. [Project Overview](#1--project-overview)
2. [The Game World](#2--the-game-world)
3. [Educational Mission](#3--educational-mission)
4. [RF Engineering Fundamentals](#4--rf-engineering-fundamentals)
5. [Understanding Passive Intermodulation](#5--understanding-passive-intermodulation)
6. [Technical Frequency Calculations](#6--technical-frequency-calculations)
7. [System Architecture](#7--system-architecture)
8. [Technical Architecture Diagram](#8--technical-architecture-diagram)
9. [RF Simulation Engine](#9--rf-simulation-engine)
10. [Interactive Spectrum Analyzer](#10--interactive-spectrum-analyzer)
11. [PIM Investigation Engine](#11--pim-investigation-engine)
12. [Gameplay and Mission System](#12--gameplay-and-mission-system)
13. [Educational Laboratories](#13--educational-laboratories)
14. [Technology Stack](#14--technology-stack)
15. [Data Architecture](#15--data-architecture)
16. [User Interface and Visual Design](#16--user-interface-and-visual-design)
17. [Learning Progression and Assessment](#17--learning-progression-and-assessment)
18. [Development and Installation](#18--development-and-installation)
19. [Testing, Safety, and Technical Validation](#19--testing-safety-and-technical-validation)
20. [Development Roadmap and Grand Finale](#20--development-roadmap-and-grand-finale)

---

# 1 — PROJECT OVERVIEW

## What is Rusty Bolt Rescue?

Rusty Bolt Rescue is a story-driven educational game that teaches telecommunications engineering through practical simulated challenges.

The player joins an engineering rescue team led by Dr. Nova. Their assignment is to investigate wireless network incidents and restore communications infrastructure.

The first mystery appears simple:

A major concert stadium is experiencing wireless communication problems. Engineers have noticed unusual signals on a spectrum analyzer. A maintenance inspection also reveals several suspicious metal connections.

Could a loose or corroded contact be generating unwanted RF signals?

The player must investigate.

## Core experience

The game combines six experiences:

| Experience | Description |
|---|---|
| Adventure | Explore fictional telecommunications environments. |
| Engineering | Learn radio-frequency principles. |
| Simulation | Experiment with carriers, signals, and nonlinear components. |
| Mystery | Investigate interference using evidence. |
| Restoration | Repair fictional infrastructure and verify improvements. |
| Education | Progress through structured engineering lessons. |

## Core design philosophy

Rusty Bolt Rescue should not feel like a textbook disguised as a game.

Players should learn difficult concepts because they need that knowledge to solve interesting problems.

Instead of simply reading that two RF carriers can create intermodulation products, players configure two frequencies and observe the resulting spectrum.

Instead of being told that a damaged connector may cause problems, players inspect the installation, compare measurements, and investigate the possible fault.

## Main gameplay loop

```mermaid
flowchart TD
    A["Receive an engineering emergency"] --> B["Explore the location"]
    B --> C["Inspect network infrastructure"]
    C --> D["Collect symptoms and clues"]
    D --> E["Perform RF measurements"]
    E --> F["Analyze spectrum data"]
    F --> G["Calculate possible interference"]
    G --> H["Form competing hypotheses"]
    H --> I["Test the suspected cause"]
    I --> J["Perform authorized intervention"]
    J --> K["Compare before and after results"]
    K --> L["Write engineering report"]
    L --> M["Earn experience and unlock missions"]
    M --> A
```

## Project objectives

- Make RF engineering accessible to beginners.
- Teach PIM through interactive experiments.
- Demonstrate the difference between a symptom and a confirmed cause.
- Create a technically consistent spectrum simulation.
- Teach measurement interpretation and diagnostic reasoning.
- Build a replayable engineering adventure.

---

# 2 — THE GAME WORLD

## Aether City

The game takes place in a fictional city called **Aether City**.

Its infrastructure depends on wireless communications. Every district introduces different engineering problems and educational opportunities.

### The five main districts

| District | Environment | Engineering focus |
|---|---|---|
| Starlight Entertainment | Concert stadiums and venues | High-density wireless systems |
| Belle Avenue | Commercial rooftops | Antennas and RF connections |
| Solstice Botanical | Outdoor infrastructure | Propagation and environmental effects |
| MetroLink | Transport infrastructure | Network coverage and reliability |
| Aurora Research | Advanced laboratories | RF measurement and experimentation |

## Example environment

A stadium mission may contain:

- Cellular antennas.
- Remote radio units.
- Feeders and connectors.
- Equipment cabinets.
- Metal handrails.
- Structural supports.
- Cable trays.
- Maintenance records.
- Spectrum monitoring equipment.

Every object can provide information relevant to an investigation.

## Exploration mode

Players can move around the environment and inspect objects.

An object may reveal:

- Its fictional equipment identification.
- Installation condition.
- Maintenance history.
- Possible engineering significance.
- Available inspection actions.
- Associated measurements.

The game should distinguish visual clues from confirmed engineering evidence.

For example, rust on a bolt may justify closer inspection. It does not, by itself, prove that the bolt is generating PIM.

---

# 3 — EDUCATIONAL MISSION

## Learning from beginner to engineer

The educational system introduces concepts progressively.

| Level | Learning area | Example activity |
|---|---|---|
| 1 | Basic electricity | Understand voltage and current |
| 2 | RF fundamentals | Explore radio-frequency signals |
| 3 | Frequency | Identify carriers and frequency bands |
| 4 | Wavelength | Calculate wavelength |
| 5 | Antennas | Explore radiation and propagation |
| 6 | RF power | Understand watts and milliwatts |
| 7 | Decibels | Work with dBm and dBc |
| 8 | Spectrum analysis | Read spectral traces |
| 9 | Nonlinearity | Explore nonlinear junctions |
| 10 | PIM | Calculate intermodulation products |
| 11 | Measurement | Conduct simulated investigations |
| 12 | Engineering | Present a defensible diagnosis |

## Educational principles

### Learn

Introduce a concept using clear explanations and diagrams.

### Experiment

Allow the learner to change variables and observe results.

### Investigate

Present an engineering problem that requires the learner to use the concept.

### Explain

Ask the learner to describe why the result occurred.

### Apply

Introduce a more complicated mission using the same principle.

## Dr. Nova — Engineering mentor

Dr. Nova is the player's educational guide.

She should:

- Introduce new engineering concepts.
- Explain unfamiliar terminology.
- Ask diagnostic questions.
- Offer progressive hints.
- Explain incorrect answers.
- Connect laboratory experiments to real engineering scenarios.
- Clearly distinguish simplified game models from professional engineering practice.

Example mentor dialogue:

> "Look at the two carrier frequencies. Before you inspect that rusty connection, calculate where the third-order products should appear. Then compare your prediction with the spectrum."

---

# 4 — RF ENGINEERING FUNDAMENTALS

The RF Academy introduces the physical principles behind wireless communications.

## What is radio frequency?

Radio frequency refers to electromagnetic signals used for wireless communication and other applications.

A radio system can include:

- A transmitter.
- A transmission path.
- An antenna.
- A receiving antenna.
- A receiver.
- Signal-processing equipment.

## Frequency and wavelength

Frequency describes the number of cycles per second.

It is measured in hertz (Hz).

Wavelength is the physical distance occupied by one complete cycle of a wave.

The relationship is:

\[
\lambda = \frac{c}{f}
\]

Where:

- \(\lambda\) = wavelength in metres.
- \(c\) = speed of light in metres per second.
- \(f\) = frequency in hertz.

For a simplified educational calculation, use:

\[
c \approx 3 \times 10^8 \text{ m/s}
\]

Example:

At 900 MHz:

\[
\lambda =
\frac{300,000,000}{900,000,000}
\]

\[
\lambda \approx 0.333 \text{ m}
\]

## RF learning laboratory

Players should be able to:

1. Change the frequency.
2. Observe the wavelength.
3. Compare different signals.
4. Explore the relationship between frequency and wavelength.
5. Complete practical calculation challenges.

## RF visualization

```mermaid
flowchart LR
    A["RF Signal Generator"] --> B["Transmitter"]
    B --> C["Transmission Line"]
    C --> D["Antenna"]
    D --> E["Electromagnetic Wave"]
    E --> F["Receiving Antenna"]
    F --> G["Receiver"]
    G --> H["Signal Processing"]
```

The visualization should help players understand that wireless communication involves a complete signal path rather than an isolated antenna.

---

# 5 — UNDERSTANDING PASSIVE INTERMODULATION

## What is PIM?

Passive Intermodulation, commonly called PIM, is an unwanted signal-generation phenomenon associated with nonlinear behavior in passive RF components or connections.

When two or more RF signals pass through a nonlinear system, additional frequency components can appear.

These unwanted products may interfere with a receiver if they fall within a sensitive receive band.

## Possible physical sources

The game should introduce possible sources such as:

- Loose metal-to-metal contacts.
- Corroded connections.
- Contaminated contact surfaces.
- Damaged connectors.
- Poorly assembled RF connections.
- Certain nonlinear junctions.
- Problematic metal structures or contacts near RF infrastructure.

The presence of rust is a clue, not proof.

A confirmed diagnosis requires measurements and evidence.

## Passive versus active intermodulation

| Category | Explanation |
|---|---|
| Passive intermodulation | Unwanted products associated with nonlinear passive structures or contacts |
| Active intermodulation | Unwanted products generated by nonlinear active electronic devices |
| External interference | Signals originating outside the equipment under investigation |
| Receiver overload | Excessive input signals affecting receiver behavior |
| Network congestion | Demand exceeding available network capacity |

Players must learn that these are different mechanisms.

## The rusty bolt experiment

The player compares five simulated conditions:

1. Clean and stable connection.
2. Loose connection.
3. Corroded contact.
4. Contaminated contact.
5. Dissimilar-metal junction.

The simulator changes an illustrative nonlinear response according to its selected model parameters.

It should not imply that every rusty or loose connection necessarily generates a particular PIM level.

## Conceptual illustration

```mermaid
flowchart TD
    A["RF Carrier 1"] --> C["Nonlinear Contact"]
    B["RF Carrier 2"] --> C
    C --> D["Original RF Signals"]
    C --> E["Additional Spectral Products"]
    E --> F["Possible Receiver Interference"]
```

The illustration is conceptual. The actual simulator must calculate the frequency locations and use clearly documented assumptions for signal amplitudes.

---

# 6 — TECHNICAL FREQUENCY CALCULATIONS

## Two-tone intermodulation

The two-tone experiment introduces two carrier frequencies:

\[
f_1
\]

and

\[
f_2
\]

A nonlinear system can generate additional spectral components.

The third-order products of particular interest are:

\[
f_{IM3a}=2f_1-f_2
\]

\[
f_{IM3b}=2f_2-f_1
\]

## Worked example

Assume:

\[
f_1 = 900\text{ MHz}
\]

\[
f_2 = 910\text{ MHz}
\]

The first third-order product is:

\[
2(900)-910=890\text{ MHz}
\]

The second third-order product is:

\[
2(910)-900=920\text{ MHz}
\]

<details>
<summary>View calculated results</summary>

| Signal | Frequency |
|---|---:|
| Carrier 1 | 900 MHz |
| Carrier 2 | 910 MHz |
| Lower third-order product | 890 MHz |
| Upper third-order product | 920 MHz |

</details>

## Frequency calculator requirements

The calculator should:

- Accept two carrier frequencies.
- Support Hz, kHz, MHz, and GHz.
- Convert values into a consistent internal unit.
- Calculate the lower third-order product.
- Calculate the upper third-order product.
- Validate input values.
- Display units.
- Explain each calculation.
- Show whether a product falls inside a configured receive band.

## Fifth-order products

Advanced lessons can introduce fifth-order products.

Examples of common two-tone fifth-order frequency combinations include:

\[
3f_1-2f_2
\]

\[
3f_2-2f_1
\]

The simulator should explain that frequency location and signal amplitude are different questions.

Calculating a possible product frequency does not establish that the product is present at a measurable level.

## dBm and dBc

dBm expresses absolute power relative to 1 milliwatt.

\[
P_{dBm}=10\log_{10}(P_{mW})
\]

dBc expresses a signal level relative to a carrier.

For example:

- Carrier level: 43 dBm.
- Unwanted product: -97 dBm.

The relative level is:

\[
-97-43=-140\text{ dBc}
\]

The game should emphasize that dBm and dBc are not interchangeable.

---

# 7 — SYSTEM ARCHITECTURE

Rusty Bolt Rescue should use a modular architecture.

The story, learning content, game state, simulation, and reporting systems should remain separate.

This separation makes the project easier to test, maintain, expand, and validate.

## Main application layers

| Layer | Responsibility |
|---|---|
| Presentation | Screens, menus, visualizations |
| Game application | Player actions and mission progression |
| Learning | Lessons, questions, hints, assessments |
| Scenario | Mission definitions and environment setup |
| Simulation | RF calculations and modeled behavior |
| Investigation | Evidence, hypotheses, diagnostic results |
| Persistence | Saved progress and reports |
| Testing | Mathematical and gameplay verification |

## Architecture principles

1. Keep engineering calculations outside UI components.
2. Use typed interfaces for important data.
3. Separate fictional story content from simulation rules.
4. Keep measurement assumptions visible.
5. Make simulation runs reproducible.
6. Validate scenario data before execution.
7. Record important player actions and simulation events.

## Suggested source structure

```text
rusty-bolt-rescue/
│
├── public/
│   ├── images/
│   ├── icons/
│   ├── audio/
│   └── environments/
│
├── src/
│   ├── app/
│   ├── components/
│   ├── features/
│   │   ├── academy/
│   │   ├── missions/
│   │   ├── exploration/
│   │   ├── spectrum/
│   │   ├── investigations/
│   │   └── profile/
│   │
│   ├── simulation/
│   │   ├── frequency/
│   │   ├── nonlinear/
│   │   ├── spectrum/
│   │   ├── propagation/
│   │   └── measurement/
│   │
│   ├── scenarios/
│   ├── content/
│   ├── state/
│   ├── services/
│   ├── types/
│   ├── utils/
│   └── tests/
│
├── docs/
│   ├── architecture/
│   ├── engineering/
│   ├── curriculum/
│   └── game-design/
│
├── package.json
├── tsconfig.json
└── README.md
```

---

# 8 — TECHNICAL ARCHITECTURE DIAGRAM

## High-level system

The application connects the player interface to a deterministic simulation and investigation pipeline.

```mermaid
flowchart TB
    U["Player"] --> UI["React User Interface"]

    UI --> GAME["Game Application Layer"]
    GAME --> STORY["Story and Mission Runtime"]
    GAME --> LEARN["Learning and Assessment"]
    GAME --> STATE["Game State Management"]

    STORY --> SCENARIO["Scenario Manifest"]
    SCENARIO --> SIM["Simulation Engine"]

    SIM --> FREQ["Frequency Engine"]
    SIM --> NONLIN["Nonlinear Model"]
    SIM --> SPEC["Spectrum Engine"]
    SIM --> NET["Network Model"]

    FREQ --> EVENTS["Simulation Events"]
    NONLIN --> EVENTS
    SPEC --> EVENTS
    NET --> EVENTS

    EVENTS --> INVEST["Investigation Engine"]
    INVEST --> REPORT["Engineering Report"]

    STATE --> SAVE["Persistence Layer"]
    REPORT --> SAVE
    LEARN --> SAVE
```

## Simulation execution sequence

```mermaid
sequenceDiagram
    actor Player
    participant UI as Game Interface
    participant Scenario as Scenario Runtime
    participant Engine as RF Simulation
    participant Investigation as Investigation System
    participant Report as Report Generator

    Player->>UI: Start mission
    UI->>Scenario: Load scenario
    Scenario->>Engine: Initialize simulation
    Engine-->>Scenario: Initial state
    Scenario-->>UI: Display environment

    Player->>UI: Configure two RF carriers
    UI->>Engine: Submit measurement command
    Engine->>Engine: Calculate candidate products
    Engine-->>UI: Return simulated spectrum

    Player->>UI: Record evidence
    UI->>Investigation: Submit evidence
    Investigation-->>UI: Update hypotheses

    Player->>UI: Complete diagnosis
    UI->>Report: Generate report
    Report-->>Player: Present engineering findings
```

## Important engineering requirement

The simulation engine should not depend on React rendering.

The same simulation should produce the same results when provided with the same:

- Scenario configuration.
- Initial state.
- Player commands.
- Model parameters.
- Random seed, if randomness is used.

This supports reproducibility and reliable automated testing.

---

# 9 — RF SIMULATION ENGINE

## Purpose

The RF Simulation Engine is the technical heart of Rusty Bolt Rescue.

It provides the modeled behavior used by the spectrum analyzer, laboratory experiments, and investigation missions.

## Core modules

### Frequency Engine

Responsibilities:

- Store carrier frequencies.
- Normalize frequency units.
- Calculate candidate intermodulation products.
- Detect frequency relationships.
- Identify receive-band overlap.

### Nonlinear Component Engine

Responsibilities:

- Represent simplified nonlinear input-output behavior.
- Generate modeled harmonics and intermodulation products.
- Support configurable component characteristics.
- Simulate different contact conditions.
- Document model assumptions.

### Spectrum Engine

Responsibilities:

- Generate frequency-axis data.
- Represent spectral peaks.
- Display measurement traces.
- Show noise floors.
- Support markers and measurements.
- Compare before-and-after traces.

### Measurement Engine

Responsibilities:

- Represent simulated measurement configurations.
- Track measurement bandwidth.
- Track noise-floor assumptions.
- Record instrument settings.
- Support repeatability exercises.
- Present uncertainty where modeled.

### Investigation Engine

Responsibilities:

- Generate candidate faults.
- Track clues and hypotheses.
- Store measurement evidence.
- Evaluate diagnostic reasoning.
- Generate engineering reports.

## Example frequency calculation module

```typescript
export interface TwoToneInput {
  f1Hz: number;
  f2Hz: number;
}

export interface ThirdOrderProducts {
  lowerHz: number;
  upperHz: number;
}

export function calculateThirdOrderProducts(
  input: TwoToneInput
): ThirdOrderProducts {
  const { f1Hz, f2Hz } = input;

  if (!Number.isFinite(f1Hz) || !Number.isFinite(f2Hz)) {
    throw new Error("Frequencies must be finite numbers.");
  }

  if (f1Hz <= 0 || f2Hz <= 0) {
    throw new Error("Frequencies must be greater than zero.");
  }

  if (f1Hz === f2Hz) {
    throw new Error("Two distinct carrier frequencies are required.");
  }

  const lowerHz = 2 * Math.min(f1Hz, f2Hz) -
    Math.max(f1Hz, f2Hz);

  const upperHz = 2 * Math.max(f1Hz, f2Hz) -
    Math.min(f1Hz, f2Hz);

  return {
    lowerHz,
    upperHz
  };
}
```

This example calculates the two common third-order products for two distinct carriers. Production code should also define behavior for unusual frequency relationships and validate all scenario inputs.

## Simulation model boundary

The game should clearly distinguish:

- Exact arithmetic calculations.
- Simplified educational models.
- Simulated instrument displays.
- Real-world measurement requirements.

A mathematically correct frequency calculation does not make an amplitude model physically accurate.

---

# 10 — INTERACTIVE SPECTRUM ANALYZER

## Purpose

The spectrum analyzer is one of the most important gameplay systems.

It teaches players to interpret signals rather than simply recognize visual patterns.

## Main interface

The analyzer should contain:

- Frequency axis.
- Power axis.
- Spectral peaks.
- Carrier markers.
- Intermodulation markers.
- Noise-floor display.
- Measurement bandwidth.
- Reference level.
- Span and center-frequency controls.
- Trace controls.
- Before-and-after comparison.

## Example conceptual display

```text
POWER
(dBm)

  0 ┤
-20 ┤
-40 ┤
-60 ┤
-80 ┤
-97 ┤              ▲
-100┤              │  Simulated unwanted product
-120┤──────────────┴──────────────── Noise floor
    └───────────────────────────────────────
       890       900       910       920
                 FREQUENCY (MHz)
```

This is a conceptual illustration, not a measured spectrum.

## Interactive controls

Players should be able to:

1. Change center frequency.
2. Change frequency span.
3. Adjust reference level.
4. Place frequency markers.
5. Read the difference between two markers.
6. Toggle traces.
7. Compare measurement runs.
8. Identify candidate products.

## Learning challenges

- Find the two strongest carriers.
- Identify the lower third-order product.
- Identify the upper third-order product.
- Determine whether a product overlaps a receive band.
- Distinguish a spectral peak from the noise floor.
- Explain why a trace alone may not establish the physical cause.

## Accessibility

The analyzer must provide a text-based measurement summary for users who cannot interpret the visual graph.

---

# 11 — PIM INVESTIGATION ENGINE

## The signature gameplay system

The PIM Investigation Engine creates technically meaningful engineering mysteries.

Each scenario contains a network, a collection of possible faults, measurement data, clues, and one or more defensible explanations.

## Investigation components

| Component | Purpose |
|---|---|
| Scenario generator | Creates the incident |
| Carrier configuration | Defines RF signals |
| Nonlinear model | Creates simulated products |
| Environmental state | Describes physical conditions |
| Maintenance history | Provides historical clues |
| Measurement records | Supplies technical evidence |
| Hypothesis manager | Tracks possible explanations |
| Diagnostic evaluator | Reviews the player's conclusion |
| Report generator | Documents findings |

## Possible competing diagnoses

- Passive intermodulation.
- External interference.
- Receiver overload.
- Damaged or poorly connected equipment.
- Cable or connector problems.
- Network congestion.
- Incorrect measurement configuration.

## Evidence-based investigation

A player should not receive full diagnostic credit merely for finding rust.

A stronger investigation might include:

1. Identify a reported service symptom.
2. Inspect the network layout.
3. Record the carrier frequencies.
4. Calculate candidate intermodulation products.
5. Inspect spectrum measurements.
6. Check receive-band overlap.
7. Examine physical connections.
8. Compare alternative explanations.
9. Perform an authorized simulated intervention.
10. Repeat measurements using a comparable configuration.
11. Document the result.

## Investigation logic

```mermaid
flowchart TD
    A["Incident reported"] --> B["Collect initial symptoms"]
    B --> C["Inspect network and equipment"]
    C --> D["Review spectrum measurements"]
    D --> E{"Candidate products match?"}

    E -->|No| F["Investigate other interference causes"]
    E -->|Yes| G["Inspect possible nonlinear sources"]

    G --> H["Collect additional evidence"]
    H --> I{"Diagnosis sufficiently supported?"}

    I -->|No| J["Perform another test"]
    J --> H

    I -->|Yes| K["Authorize intervention"]
    K --> L["Repeat comparable measurements"]
    L --> M["Document findings"]
```

## Diagnostic scoring

A proposed scoring model:

| Criterion | Example weighting |
|---|---:|
| Correct frequency calculations | 20% |
| Spectrum interpretation | 20% |
| Evidence collection | 20% |
| Alternative diagnosis evaluation | 15% |
| Safe intervention selection | 10% |
| Before-and-after verification | 10% |
| Engineering report quality | 5% |

These weights are configurable game-design values, not professional engineering certification criteria.

---

# 12 — GAMEPLAY AND MISSION SYSTEM

## Mission structure

Every mission should contain:

- Mission title.
- Location.
- Story introduction.
- Learning objectives.
- Network configuration.
- Equipment list.
- Symptoms.
- Clues.
- Measurement tasks.
- Investigation tasks.
- Success conditions.
- Debriefing.

## Example mission: The Stadium Mystery

**Location:** Starlight International Stadium

**Incident:** Wireless service quality has deteriorated during a major concert.

**Initial clues:**

- Multiple users report connectivity problems.
- An engineer reports unusual spectral activity.
- A maintenance record identifies an older outdoor connection.
- A nearby equipment cabinet contains several components requiring inspection.

**Player objectives:**

1. Review the incident report.
2. Inspect the simulated network.
3. Identify the relevant carrier frequencies.
4. Calculate candidate third-order products.
5. Inspect the spectrum.
6. Identify possible receive-band interference.
7. Investigate physical components.
8. Compare competing diagnoses.
9. Select an authorized maintenance action.
10. Verify the simulated result.
11. Produce a final report.

## Mission difficulty

| Difficulty | Characteristics |
|---|---|
| Beginner | One main concept and guided hints |
| Intermediate | Multiple clues and two competing explanations |
| Advanced | Multiple measurements and more than one possible fault |
| Expert | Multiple simultaneous problems and incomplete evidence |

## Replayability

Randomized missions can vary:

- Carrier frequencies.
- Equipment configurations.
- Environmental conditions.
- Maintenance records.
- Fault combinations.
- Measurement settings.
- Misleading but realistic clues.

Every generated scenario must remain internally consistent and have a reproducible solution path.

---

# 13 — EDUCATIONAL LABORATORIES

The RF Laboratory provides a safe place to experiment without time pressure.

## Laboratory modules

### 1. RF Fundamentals Laboratory

Explore frequency, wavelength, amplitude, and signal behavior.

### 2. Antenna Laboratory

Experiment with simplified antenna patterns, orientation, and propagation.

### 3. RF Power Laboratory

Convert between watts, milliwatts, and dBm.

### 4. Decibel Laboratory

Understand logarithmic relationships and relative power.

### 5. Spectrum Analyzer Laboratory

Read spectral traces and measurement markers.

### 6. Two-Tone PIM Laboratory

Configure two carriers and calculate third-order products.

### 7. Nonlinear Junction Laboratory

Explore illustrative nonlinear contact behavior.

### 8. Receiver Desensitization Laboratory

Adjust wanted signals, unwanted signals, filtering, and receiver noise assumptions.

### 9. Cable Fault Laboratory

Investigate damaged cables, poor terminations, and connector problems.

### 10. Engineering Report Laboratory

Turn measurements and observations into a structured technical report.

## Laboratory workflow

```mermaid
flowchart LR
    A["Select Experiment"] --> B["Read Objective"]
    B --> C["Configure Equipment"]
    C --> D["Run Simulation"]
    D --> E["Observe Result"]
    E --> F["Answer Questions"]
    F --> G["Save Notebook Entry"]
    G --> H["Unlock Next Challenge"]
```

## Learning notebook

The notebook should store:

- Lesson notes.
- Important formulas.
- Calculations.
- Measurement records.
- Screenshots or trace references.
- Investigation findings.
- Incorrect assumptions and corrections.
- Completed engineering reports.

---

# 14 — TECHNOLOGY STACK

The following is the proposed implementation stack. Specific choices can be adjusted during development.

| Area | Proposed technology | Purpose |
|---|---|---|
| Web application | React | Application interface |
| Language | TypeScript | Typed application and simulation logic |
| Styling | Tailwind CSS | Responsive design system |
| Game state | Zustand | Client-side game state |
| 2D rendering | HTML Canvas / PixiJS | Interactive environments |
| 3D rendering | Three.js | Optional advanced environments |
| Animation | Framer Motion | Interface and character transitions |
| RF calculations | TypeScript modules | Deterministic engineering calculations |
| Persistence | Supabase | Optional account and cloud progress |
| AI mentor | LLM API integration | Optional adaptive guidance |
| Audio | Web Audio API | Sound effects and ambience |
| Unit testing | Vitest | Calculation and logic tests |
| Browser testing | Playwright | End-to-end testing |

## Architectural recommendations

- Use React for application screens and controls.
- Keep complex visual rendering in dedicated rendering modules.
- Use TypeScript for engineering calculations.
- Run computationally expensive simulations in a Web Worker where appropriate.
- Keep saved player progress separate from transient simulation state.
- Make cloud persistence optional where practical.
- Avoid sending private learner data to external services without a clear need and user consent.

## Proposed dependency installation

```bash
npm install react react-dom zustand
npm install framer-motion
npm install three
npm install pixi.js
npm install
```

Development dependencies:

```bash
npm install -D typescript vite
npm install -D vitest
npm install -D @playwright/test
npm install -D tailwindcss
```

The exact commands and versions should be finalized against the chosen application template.

---

# 15 — DATA ARCHITECTURE

## Core data domains

Keep these data types separate:

1. Player profile.
2. Story content.
3. Learning content.
4. Scenario configuration.
5. Network topology.
6. Simulation state.
7. Measurement evidence.
8. Investigation hypotheses.
9. Engineering reports.
10. Progress and rewards.

## Example TypeScript interfaces

```typescript
export interface Carrier {
  id: string;
  frequencyHz: number;
  powerDbm: number;
  label: string;
}

export interface ReceiveBand {
  id: string;
  name: string;
  lowerHz: number;
  upperHz: number;
}

export interface MeasurementConfig {
  centerFrequencyHz: number;
  spanHz: number;
  resolutionBandwidthHz: number;
  noiseFloorDbm: number;
}

export interface EvidenceItem {
  id: string;
  category: string;
  description: string;
  sourceId: string;
  timestamp: string;
}

export interface InvestigationHypothesis {
  id: string;
  title: string;
  explanation: string;
  evidenceIds: string[];
  status: "unverified" | "supported" | "rejected";
}

export interface MissionScenario {
  id: string;
  title: string;
  location: string;
  carriers: Carrier[];
  receiveBands: ReceiveBand[];
  measurement: MeasurementConfig;
  objectives: string[];
}
```

## Example scenario manifest

```json
{
  "id": "stadium-pim-001",
  "title": "The Stadium Mystery",
  "location": "Starlight International Stadium",
  "difficulty": "beginner",
  "educationalObjectives": [
    "Identify two RF carriers",
    "Calculate third-order products",
    "Interpret a simulated spectrum"
  ],
  "carriers": [
    {
      "id": "carrier-1",
      "frequencyHz": 900000000,
      "powerDbm": 43,
      "label": "Carrier A"
    },
    {
      "id": "carrier-2",
      "frequencyHz": 910000000,
      "powerDbm": 43,
      "label": "Carrier B"
    }
  ],
  "model": {
    "type": "educational-two-tone",
    "version": "1.0"
  }
}
```

This is a fictional teaching scenario. A complete scenario must also define the nonlinear model, measurement configuration, noise assumptions, and expected learning outcomes.

## Data validation

Scenario data should be validated before the simulation begins.

Check:

- Required identifiers.
- Valid frequency values.
- Valid units.
- Distinct carrier frequencies.
- Valid receive-band boundaries.
- Measurement configuration.
- Model version.
- Supported scenario types.

---

# 16 — USER INTERFACE AND VISUAL DESIGN

## Visual identity

Rusty Bolt Rescue should feel like a premium science museum combined with a futuristic engineering adventure.

### Color direction

| Color | Suggested use |
|---|---|
| Midnight navy | Main background |
| Electric cyan | RF signals and primary actions |
| Violet | Advanced engineering features |
| Soft white | Main text |
| Cool grey | Secondary information |
| Amber | Warnings and attention |
| Green | Verified mission outcomes |

## Main navigation

```text
RUSTY BOLT RESCUE

MISSION CONTROL
RF ENGINEERING ACADEMY
RF LABORATORY
AETHER CITY
SPECTRUM ANALYZER
PIM INVESTIGATIONS
ENGINEERING NOTEBOOK
MY ENGINEER PROFILE
SETTINGS
```

## Main dashboard

The home screen should feature:

- Dr. Nova.
- Current mission.
- Learning progress.
- Engineering level.
- Laboratory access.
- Mission map.
- Recent achievements.
- New investigation alerts.

## Core screens

| Screen | Main purpose |
|---|---|
| Welcome | Introduce the game |
| Mission Control | Select investigations |
| City Map | Explore locations |
| RF Academy | Learn technical concepts |
| RF Laboratory | Run experiments |
| Spectrum Analyzer | Interpret signals |
| Investigation Board | Organize evidence |
| Equipment Inspection | Examine components |
| Engineering Notebook | Save findings |
| Mission Debrief | Review performance |

## Responsive design

Support:

- Desktop computers.
- Tablets.
- Mobile devices.
- Keyboard navigation.
- Screen readers.
- Reduced-motion preferences.

Important engineering data should remain readable on narrow screens.

---

# 17 — LEARNING PROGRESSION AND ASSESSMENT

## Engineering career

Players begin as junior RF technicians.

They progress through increasingly advanced engineering assignments.

```mermaid
flowchart TD
    A["RF Explorer"] --> B["Junior RF Technician"]
    B --> C["RF Laboratory Trainee"]
    C --> D["Telecommunications Engineer"]
    D --> E["Senior RF Investigator"]
    E --> F["PIM Specialist"]
    F --> G["Master RF Engineer"]
```

## Rewards

Rewards should recognize understanding and sound investigation habits.

Examples:

- Frequency Explorer.
- Antenna Apprentice.
- Spectrum Detective.
- Decibel Specialist.
- PIM Investigator.
- Measurement Expert.
- Network Rescuer.
- Master RF Engineer.

## Assessment types

- Multiple-choice questions.
- Frequency calculations.
- Spectrum interpretation.
- Interactive laboratory experiments.
- Fault identification.
- Evidence classification.
- Written engineering explanations.
- Full investigation reports.

## Adaptive learning

The game can identify concepts that need more practice.

For example:

If a player repeatedly confuses dBm and dBc, Dr. Nova can recommend a short power-measurement exercise.

If a player calculates the wrong third-order product, the system can provide a visual explanation of the formula.

## Teacher dashboard

An optional classroom mode can allow educators to:

- Assign missions.
- View student progress.
- Review assessment results.
- Identify difficult concepts.
- Assign laboratory activities.
- Review fictional engineering reports.

---

# 18 — DEVELOPMENT AND INSTALLATION

## Requirements

Recommended development environment:

- Node.js LTS.
- npm.
- Git.
- A modern code editor.
- A modern web browser.

## Clone the repository

```bash
git clone https://github.com/YOUR-USERNAME/rusty-bolt-rescue.git

cd rusty-bolt-rescue
```

## Install dependencies

```bash
npm install
```

## Start development server

```bash
npm run dev
```

## Run tests

```bash
npm run test
```

## Build for production

```bash
npm run build
```

## Suggested package scripts

```json
{
  "scripts": {
    "dev": "vite",
    "build": "tsc -b && vite build",
    "preview": "vite preview",
    "test": "vitest",
    "test:e2e": "playwright test",
    "typecheck": "tsc --noEmit"
  }
}
```

These scripts are a proposed project configuration and may need adjustment to match the repository's actual setup.

## Environment variables

If optional external services are added, use environment variables.

Example:

```bash
VITE_SUPABASE_URL=
VITE_SUPABASE_ANON_KEY=
VITE_AI_MENTOR_ENDPOINT=
```

Do not commit secret keys or private credentials.

Client-side environment variables are public to users of the built application. Private service credentials must remain on a protected server.

## First development milestone

Do not attempt to build the entire game at once.

Start with one complete vertical slice:

1. Load one mission.
2. Display two carrier frequencies.
3. Calculate third-order products.
4. Render a simulated spectrum.
5. Let the player record evidence.
6. Evaluate a diagnosis.
7. Generate a reproducible report.

Once this path works reliably, expand the game.

---

# 19 — TESTING, SAFETY, AND TECHNICAL VALIDATION

## Why testing matters

An educational engineering game must not teach incorrect calculations or misleading diagnostic conclusions.

Every mathematical function should have automated tests.

Every simulation model should document its assumptions.

Every mission should have a validated solution path.

## Frequency calculation tests

Example using Vitest:

```typescript
import { describe, expect, it } from "vitest";

import {
  calculateThirdOrderProducts
} from "../simulation/frequency/thirdOrder";

describe("Third-order products", () => {
  it("calculates the expected two-tone products", () => {
    const result = calculateThirdOrderProducts({
      f1Hz: 900_000_000,
      f2Hz: 910_000_000
    });

    expect(result.lowerHz).toBe(890_000_000);
    expect(result.upperHz).toBe(920_000_000);
  });

  it("rejects non-positive frequencies", () => {
    expect(() =>
      calculateThirdOrderProducts({
        f1Hz: 0,
        f2Hz: 910_000_000
      })
    ).toThrow();
  });
});
```

## Testing categories

| Test type | What it validates |
|---|---|
| Unit tests | Individual calculation functions |
| Integration tests | Communication between modules |
| Scenario tests | Mission configuration and solution validity |
| Visual tests | Important interface behavior |
| Accessibility tests | Keyboard and screen-reader paths |
| End-to-end tests | Complete player journey |
| Regression tests | Previously fixed issues |

## Important technical safeguards

The game must clearly communicate that:

- It is an educational simulation.
- Its spectrum traces are simulated unless explicitly connected to real measurement equipment.
- A visual indication of corrosion is not proof of PIM.
- A calculated intermodulation frequency does not prove a signal exists.
- A spectrum peak does not independently identify its physical source.
- Network congestion and RF interference are different problems.
- Real-world RF maintenance must follow applicable safety procedures, authorization, and equipment documentation.

## Real-world safety

Rusty Bolt Rescue should never encourage unqualified players to work on live telecommunications infrastructure.

Real installations may involve:

- RF exposure.
- Elevated work.
- Electrical hazards.
- Structural hazards.
- Weather exposure.
- Restricted work areas.
- Service interruptions.

All physical maintenance in the game should be presented as a fictional, authorized simulation.

## Definition of done

A feature is ready when:

- Its calculations have tests.
- Its assumptions are documented.
- Its interface is accessible.
- Its scenario data is validated.
- Its results are reproducible.
- Its educational explanation is understandable.
- Its failure states are handled.

---

# 20 — DEVELOPMENT ROADMAP AND GRAND FINALE

## Phase 1 — Playable foundation

**Goal:** Build the first complete investigation.

- Create the React and TypeScript application.
- Build the game navigation.
- Create the first mission.
- Implement the frequency calculator.
- Implement third-order product calculations.
- Create a basic spectrum analyzer.
- Add a simple investigation board.
- Generate a mission report.

**Milestone:** The player can complete the first stadium investigation.

## Phase 2 — Educational depth

**Goal:** Make the RF learning experience meaningful.

- Add RF fundamentals lessons.
- Add wavelength calculations.
- Add dBm and dBc exercises.
- Add the two-tone laboratory.
- Add nonlinear contact simulations.
- Add receiver desensitization lessons.
- Add the engineering notebook.

**Milestone:** The player can explain and apply the core RF concepts.

## Phase 3 — Investigation expansion

**Goal:** Introduce more realistic diagnostic reasoning.

- Add multiple possible fault sources.
- Add maintenance histories.
- Add more measurement configurations.
- Add evidence collection.
- Add before-and-after comparisons.
- Add randomized scenarios.
- Improve engineering reports.

**Milestone:** Missions require evidence-based diagnosis rather than simple object inspection.

## Phase 4 — World expansion

**Goal:** Build Aether City.

- Add the stadium environment.
- Add rooftop missions.
- Add the transportation district.
- Add environmental exploration.
- Add Dr. Nova's mentoring system.
- Add career progression.
- Add achievements.

**Milestone:** Players can explore several connected engineering environments.

## Phase 5 — Advanced simulation

**Goal:** Increase the technical depth.

- Add fifth-order intermodulation lessons.
- Add advanced measurement configuration.
- Add cable fault investigations.
- Add filters and frequency-selective systems.
- Add antenna and propagation experiments.
- Add optional 3D visualization.
- Add advanced scenario generation.

**Milestone:** The RF Laboratory supports advanced educational investigations.

## Phase 6 — Classroom and replayability

**Goal:** Make the project suitable for continued learning.

- Add teacher dashboard.
- Add mission creator.
- Add adaptive learning.
- Add student progress records.
- Add portfolio export.
- Add more fictional case studies.
- Add collaboration features where appropriate.

**Milestone:** The game supports individual and guided classroom learning.

## THE GRAND FINALE — THE INTERNATIONAL STADIUM CONCERT

The final campaign takes place at a massive international concert.

Millions of fictional viewers are watching the livestream.

The engineering team receives reports of wireless communication problems.

The player must lead the investigation.

### Final engineering objectives

1. Review customer complaints.
2. Inspect the stadium network architecture.
3. Identify the relevant RF carriers.
4. Examine spectrum analyzer traces.
5. Calculate third-order intermodulation products.
6. Investigate possible nonlinear contacts.
7. Examine external metal structures.
8. Distinguish PIM from congestion and other faults.
9. Build a defensible diagnosis.
10. Coordinate an authorized simulated intervention.
11. Compare measurements before and after the intervention.
12. Produce a complete engineering report.
13. Present findings to the international engineering review board.

### Final campaign architecture

```mermaid
flowchart TD
    A["International Concert Emergency"] --> B["Network Control Room"]
    B --> C["Review Network Architecture"]
    C --> D["Collect Customer Symptoms"]
    D --> E["RF Laboratory"]
    E --> F["Two-Tone Frequency Analysis"]
    F --> G["Spectrum Investigation"]
    G --> H["Physical Infrastructure Inspection"]
    H --> I["Compare Competing Diagnoses"]
    I --> J["Engineering Decision"]
    J --> K["Authorized Simulated Maintenance"]
    K --> L["Repeat Measurements"]
    L --> M["Generate Technical Report"]
    M --> N["International Engineering Review"]
    N --> O["MASTER RF ENGINEER"]
```

### Final reward

**UNLOCKED: MASTER RF ENGINEER**

Dr. Nova delivers the final message:

> "You didn't just fix a rusty bolt. You learned to see the invisible world of radio frequencies."

The concert succeeds. The fictional wireless network is restored. The player has completed the journey from curious beginner to confident engineering investigator.

---

# CONTRIBUTING

Contributions are welcome as the project develops.

Potential contribution areas include:

- RF educational content.
- Frequency calculation modules.
- Spectrum visualization.
- Scenario design.
- Accessibility improvements.
- Game interface design.
- Testing and documentation.
- Translation and localization.

## Suggested contribution process

1. Fork the repository.
2. Create a feature branch.
3. Make a focused change.
4. Add or update tests.
5. Run the test suite.
6. Submit a pull request with a clear explanation.

Example:

```bash
git checkout -b feature/two-tone-pim-lab

npm run test
npm run typecheck

git commit -m "Add two-tone PIM laboratory"
git push origin feature/two-tone-pim-lab
```

---

# PROJECT PRINCIPLES

Rusty Bolt Rescue is built around five principles:

1. **Learn by doing.** Every important engineering concept should have an interactive experience.
2. **Evidence before conclusions.** Players must investigate rather than guess.
3. **Technical consistency.** Calculations and simulation assumptions must be documented and tested.
4. **Accessible engineering.** Beginners should be able to learn without previous telecommunications experience.
5. **Meaningful progression.** Every mission should build toward stronger engineering understanding.

---

# LICENSE

A project license has not yet been specified.

Before publishing, select an appropriate license and add a `LICENSE` file to the repository. Review the rights for any third-party artwork, audio, libraries, and educational materials.

---

# FINAL PROJECT VISION

Rusty Bolt Rescue should become an interactive telecommunications engineering universe.

A player arrives at a beautiful city rooftop.

An emergency alert appears.

A wireless network is behaving strangely.

The player explores the installation, studies the spectrum, calculates frequencies, investigates physical infrastructure, tests competing explanations, and restores the fictional network.

Then another mystery appears.

**Two signals. One mystery. A whole city depending on you.**

Welcome to **RUSTY BOLT RESCUE — THE GREAT PIM MYSTERY.**
