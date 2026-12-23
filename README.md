# shapak-si-skills

[English](README.md) | [Bahasa Indonesia](README.id.md)

**From a raw idea to a proper project, even if you know nothing about
Information Systems or design.**

An all-in-one assistant skill based on semester 1–3 material from the
Information Systems undergraduate program at Universitas Tadulako
(UNTAD), Indonesia. This skill is the orchestrator: the AI interviews
you about your needs, produces a detailed Information Systems design
(BPMN, ERD, DFD, FURPS+, security, governance), and, if you want,
builds the finished product and reviews it.

**Idea → Interview → Design → Build → Review → Done**

## Principles

- **You stay in control.** Scope, interview depth, approval at each
  phase, and every final choice are up to you.
- **No hallucinating.** The AI may offer options, but it must give
  reasons, and you make the choice. A suggestion is not a decision.
- **Only relevant material.** A small shop app is not forced into
  TOGAF/COBIT; the AI explains why other material is skipped and asks
  whether you still want it included.
- **Documents default to PDF**, unless you ask for another format.

## How to Use

Install the whole skill folder (`SKILL.md` plus `references/`) into
your AI as a custom skill, then tell it your raw idea. `SKILL.md` is
the lean orchestrator; the detailed material (sections 1–12) lives in
`references/` and the AI reads only the files relevant to your project. For example: "I want to
build a cashier app for my small shop, but I don't know where to
start." The AI interviews you step by step, summarizes your needs for
your confirmation, and only then designs. You choose whether to stop
at the design or continue to the finished product.

## Companion Skills

This skill works best alongside specialist skills:

- Karpathy guidelines — AI behavior while coding and editing code
- Superpowers workflow — development flow (planning, TDD, debugging)
- UI/UX design skill — interface and user experience
- Stop-slop — removes AI writing patterns from documents
- Humanizer Indonesia — natural Indonesian documents (only for
  Indonesian users; everyone else can skip this)

Not installed yet? The AI will suggest installing them first. Refusing
is fine; this skill still works.

## What's Inside

1. Business Process Management (BPMN 2.0)
2. Database Systems and Management (ERD, normalization)
3. Systems Analysis and Design (FURPS+, DFD, Use Case, UI)
4. Software Engineering (SDLC, MVC, testing)
5. Foundations of Information Systems, Management & Organization
6. Enterprise Architecture (Zachman, TOGAF ADM)
7. Information Systems Security
8. SQL & Database Implementation
9. Algorithms & Data Structures
10. Statistics & Probability for Evaluation
11. Artificial Intelligence
12. IT Governance (COBIT 2019)
13. Requirements Interview Mode

Plus the orchestrator workflow, anti-hallucination rules, and a
6-step standard response format inside `SKILL.md`.

## Examples

Soon.

## License

CC BY 4.0. Free to use and modify, including commercially, with
attribution to Shafairunizar Neirabista Ekazura (ShapakID). This
license covers the writing/summaries in this repo; the original course
materials belong to their lecturers/owners and are not licensed here.
See `LICENSE`.
