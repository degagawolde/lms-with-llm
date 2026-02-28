```mermaid
flowchart TD

A[Users]
B[Frontend]
C[API Gateway]

subgraph App["Application Layer"]
D1[Auth]
D2[User Profile]
D3[Course]
D4[Assessment]
end

subgraph AI["AI Orchestration Layer"]
E1[Routing]
E2[Prompt Chains]
E3[Evaluator]
E4[Agents]
end

subgraph ML["ML & Intelligence Services"]
F1[LLMs]
F2[Recommender]
F3[Knowledge Tracing]
F4[Skill Graph]
F5[Embeddings]
F6[RAG Search]
end

subgraph DATA["Data Layer"]
G1[User DB]
G2[Content DB]
G3[Vector DB]
G4[Logs]
end

H["Monitoring | Analytics | Model Tracking"]

%% Top Flow
A --> B --> C

%% API to Application Layer
C --> D1
C --> D2
C --> D3
C --> D4

%% Application to AI Layer
D1 --> E1
D2 --> E1
D3 --> E2
D4 --> E3

%% AI to ML Services
E1 --> F1
E2 --> F6
E3 --> F3
E4 --> F2

%% ML to Data Layer
F1 --> G3
F2 --> G1
F3 --> G1
F6 --> G3

%% Data to Monitoring
G1 --> H
G2 --> H
G3 --> H
G4 --> H
```

# AI Orchestration Layer (The Brain)

## Routing Engine

- Classifier(intent, skill level, emotion state, submission type)
- Routes to --> tutor, grader, recommender, remediation

## Prompt Chain Engine

- Structured lesson generation
- Adaptive quiz pipeline
- Rubric based grading chain

## Orchestrator - Worker Engine

- AI tutor
- Curriculum Generator
- Capstone builder
- Central agent delegates (Explanation agent, quiz, feedback, skill gap analyzer)

## Evaluator - Optimizer Engine

- Essay grading refinement
- Feedback safety validation
- Hallucination reduction
- Tone control

## Parallelization Engine

- Multi-perspective grading
- Consensus scoring
- Robust answer verification
