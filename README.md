# Teaching Game Programming

As programme coordinator for the [Game Programming minor](https://www.uu.se/en/study/programme/bachelors-programme-game-design-and-programming), I designed its courses and several standalone ones, which I teach together with my colleagues on Campus Gotland. Some of my lectures, workshops and assignments have found their way onto GitHub. This is an index of them.

## [Introduction to C++ for Game Developers](https://www.uu.se/en/study/syllabus?query=a8f8f867-0d66-11f1-bf4f-d64a1a1d4914)

First-year students’ first course in C++. They learn how a program uses memory, from scope and the stack to object lifetimes, and model simple games with their own encapsulated types and the standard library’s containers and algorithms. From the start, they use the debugger to inspect the state of their running programs.


| Project | What I use it to teach |
| --- | --- |
| [Breakout lab](https://github.com/ulfben/breakout-lab-2025) | Using C++ types to model balls, paddles and bricks, and organising their behaviour in a simple game loop. |

## [Modern C++ Best Practices](https://www.uu.se/en/study/course?query=5SD818)

A course about becoming a better developer in any language, taught in C++ to students who already think they know it. :) The workshops focus on problems that carry over between languages: designing APIs that are hard to misuse, expressing intent with named algorithms and custom types, error-handling strategies, and checking work with tests and static analysis. 


| Project | What I use it to teach |
| --- | --- |
| [Algorithms workshop](https://github.com/ulfben/algorithms-workshop) | Reading loops in game code, expressing their intent with standard algorithms and checking that behaviour stays the same. |
| [Error handling workshop](https://github.com/ulfben/error-handling-workshop) | Designing an error-handling policy for a game configuration loader, from classifying failures to deciding how the caller responds. |
| [RAII and container workshop](https://github.com/ulfben/ModernCPP-RAII-Container-Workshop) | How ownership, move semantics and exception safety shape a type. The reference implementation shows how a resource manager grows into a small container usable with standard algorithms. |
| [Snake refactoring workshop](https://github.com/ulfben/snake-refactoring-workshop) | Reviewing and improving an existing game while preserving its behaviour. The workshop uses a Snake clone originally written by a first-year student. |
| [Rabin profiler workshop](https://github.com/ulfben/rabin-profiler-workshop) | Evaluating an existing C API, identifying its design trade-offs and deciding what should change when modernising it in C++. Based on Steve Rabin’s profiler from *Game Programming Gems (2000)*. |

## [Scalable Game Worlds in C++](https://www.uu.se/en/study/course?query=5SD820)

Second-year students move from games with a handful of objects to worlds with thousands. Working in one evolving codebase, they build camera culling, spatial partitioning, entity management and collision, and use observable problems and measurements to justify their choice of data structures and C++ features.

![Lecture illustration of three bombs triggering a chain reaction](assets/kotte-chain-reaction.gif)

*From the introductory lecture. One gameplay event triggers further events, so their order and the lifetime of the entities involved matter.*

| Project | What I use it to teach |
| --- | --- |
| [Kotte and the Bomberman assignment](https://github.com/ulfben/kotte/blob/master/TEACHING.md) | A small C++26 and raylib engine that each student turns into their own Bomberman-style game. The open-ended assignment lets them choose features such as chain reactions, power-ups and new enemy types. Every new rule interacts with the existing ones, giving students architectural decisions to make, verify and defend. |

## [Practical Game AI](https://www.uu.se/en/study/course?query=5SD822)

Students build complete game agents that sense their environment, make decisions and act on them. Along the way, they implement steering, pathfinding, state machines and behaviour trees, and compare architectures ranging from the sense–decide–act cycle to GOAP.


![Behaviour tree demo: a guard and a hungry patrolling agent, with the running tree drawn beside them](assets/behavior-trees.gif)

*One enemy guards the food while a patrolling agent’s hunger occasionally drives it towards it. The running behaviour tree on the left shows the decision hierarchy.*

| Project | What I use it to teach |
| --- | --- |
| [Flocking and steering](https://github.com/ulfben/boids_workshop) | How individual steering behaviours combine into flocking, and how environment interactions and performance affect the result. The demo builds up through six tagged stages, from basic movement to spatial partitioning. |
| [Behaviour tree workshop](https://github.com/ulfben/behavior_trees) | Building a mental model of a running AI by tracing its behaviour tree in the debugger, frame by frame. |
