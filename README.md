# Excellenteam - professional software bootcamp

Excellenteam is a professional bootcamp for software engineers. Admission came through a half-year preparation course, and only graduating it with honors opened the way to the bootcamp itself.

> The project repositories belong to the Excellenteam organization. This page collects my work there.

---

## The preparation course - half a year, 2025

Three tracks taught side by side, each through theory lessons and a project every two weeks:

- **Advanced C++** - one project built in stages across the whole course: a full chess game with an AI opponent
- **Advanced Python** - assignments in idiomatic Python, testing, logging and debugging
- **Linux** - working in a Linux environment, and containerizing with Docker

**Graduating with honors was the admission requirement for the bootcamp.**

### Highlight: a chess engine in C++

[chess-ex1-EB-WildEye](https://github.com/Scaleup-Excellenteam/chess-ex1-EB-WildEye) - built over the course, stage by stage:

- **AI opponent:** minimax search with alpha-beta pruning
- **Multithreaded search:** candidate moves are evaluated in parallel on a thread pool, with results collected in a thread-safe priority queue
- **Full rules:** castling, en passant, pawn promotion, the 50-move rule, threefold repetition and insufficient material
- **Engineering:** CMake build, a test suite and CI on GitHub Actions

---

## Bootcamp projects

Team projects, each built from a project brief. For each one, the part that was mine.

### Text autocomplete over a large corpus

[google-autocomplete-text-project-team-8](https://github.com/Scaleup-Excellenteam/google-autocomplete-text-project-team-8) · Python · Protocol Buffers · pytest

Fast autocomplete over a corpus of text files: for a typed prefix, it finds the sentences that contain a word starting with it, tolerating one edit - a substitution, an insertion or a deletion - and ranks the results.

- **The system:** an offline indexer builds an inverted index and serializes it with Protocol Buffers, and a separate query app loads it and answers interactively
- **My part:** the indexing algorithm. I worked in a pair with a teammate, and our shared work was committed from his account

### Container billing service

[nvidia-billing](https://github.com/Scaleup-Excellenteam/nvidia-billing) · Python · FastAPI · NumPy · Docker

A microservice that bills container usage by image: base container fee, vCPU hours, memory, storage and network traffic.

- **The system:** a FastAPI service with Pydantic schemas, a database layer, a REST controller and a Docker image, with unit and controller tests
- **My part:** the first version of the service and its mock API, its tests, and the billing calculation - usage records turned into a quantities matrix and priced in one vectorized NumPy operation

### Secure multi-client chat

[checkpoint-chat-team_two](https://github.com/Scaleup-Excellenteam/checkpoint-chat-team_two) · Python · FastAPI · WebSockets · Docker Compose

A real-time chat server for many clients in rooms, where every message passes a security pipeline before delivery: data loss prevention rules redact sensitive content, and links are checked against a URL reputation list.

- **The system:** a WebSocket server with room management and a message pipeline, a security module for DLP and URL filtering, an interactive client, and Docker Compose for the full stack
- **My part:** the test suite and the integration tests, environment configuration, room management changes, and integrating the feature branches - DLP, environment and tests - into one working build
