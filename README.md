# Excellenteam - professional software bootcamp

Excellenteam is a professional bootcamp for software engineers. Admission came through a half-year preparation course, and only graduating it with honors opened the way to the bootcamp itself.

---

## The preparation course - half a year, 2025

Three tracks taught side by side, each through theory lessons and a project every two weeks:

- **Advanced C++** - a chess game built in stages across the course, ending with an AI opponent based on minimax with alpha-beta pruning
- **Advanced Python** - assignments in idiomatic Python, testing, logging and debugging
- **Linux** - working in a Linux environment, and containerizing with Docker

**Graduating with honors was the admission requirement for the bootcamp.**

---

## Bootcamp projects

Team projects, each built from a project brief.

- **Text autocomplete over a corpus of 1,504 text files** - about 120 MB and 16.5 million words. Python, Protocol Buffers. Finds sentences with a word that starts with the typed prefix, tolerating one edit, over an inverted index built offline. My part: the indexing algorithm, built in a pair with a teammate.
- **Container cloud platform as microservices** - Python, FastAPI, NumPy, Docker. A cohort-wide microservices project: each team built one microservice of a container cloud - an orchestrator, service discovery, a UI and billing - each deployed in its own container and talking to the others through agreed APIs. My team built the billing microservice, which bills container usage by image: CPU, memory, storage and network. My part: the first version of the service and its tests, and the billing calculation as one vectorized NumPy operation.
- **Secure multi-client chat** - Python, FastAPI, WebSockets, Docker Compose. Real-time chat rooms where every message passes data loss prevention and URL filtering before delivery. My part: the test suite and integration tests, environment configuration, and merging the feature branches into one working build.
