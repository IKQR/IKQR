# Projects

**Project**: [KSU24](https://ksu24.kspu.edu/) — Zoom integration & attendance automation

**Description**: Digital e-university platform of Kherson State University (academic journals, chats, and other learning-process tooling). Built the module integrating the platform with Zoom for meeting management and automatic student attendance marking based on Zoom meeting data.

**Responsibilities**: Designed and implemented the Zoom integration module using Hexagonal (Ports & Adapters) architecture — a custom Zoom REST API v2 client (Server-to-Server OAuth) and a domain attendance-analysis service that merges Zoom participant session data into student attendance records, exposed via a django-ninja API.

**Contribution**: Automated attendance tracking, significantly cutting the time teachers spend on routine attendance processes and giving them clean, ready-to-use statistics.

**Technologies**: Python 3.13, Django 5.2.9, django-ninja, DRF, Pydantic, httpx, Celery, PostgreSQL, Redis, RabbitMQ, Docker

---

**Project**: [Aphyn](https://aphyn.org) — "Are you fruits?" indie game studio

**Description**: Open-source ECS 3D game engine in Rust that the studio builds for its own games.

**Responsibilities**: Design and showcase rather than the engine core: the Aphyn design system and editor UI, aphyn.org and docs.aphyn.org; ~20 standalone examples (rendering, custom shaders, physics, audio, UI, ECS, stress tests) and demo games such as Paddle; CI/CD and release pipelines, all built with AI assistance (Claude Code).

**Technologies**: Aphyn, Claude Code, Docusaurus, GitHub Actions

---

**Project**: [True Story Time](https://store.steampowered.com/app/2836730/True_Story_Time/?l=ukrainian) — "Are you fruits?" indie game studio, on Steam

**Description**: Party text game where friends build a "real" story together.

**Responsibilities**: Built the .NET 8 backend and self-hosted it on a Raspberry Pi 4 Linux server.

**Technologies**: .NET 8, ASP.NET, Redis, Unity
