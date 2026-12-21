# Teaching Game Programming

As programme coordinator for the [Game Programming minor](https://www.uu.se/en/study/programme/bachelors-programme-game-design-and-programming), I designed its courses and several standalone ones, which my colleagues and I teach together on Campus Gotland. Some of my lectures, workshops and assignments have found their way onto GitHub. This is an index of them.

## The Game Programming minor

Our students progress from programming foundations and mathematics to increasingly specialised game systems, applying those skills in larger game production projects alongside students from the other minors. In their third year, students choose electives and undertake research and a thesis. See the [complete programme outline](https://www.uu.se/en/study/outline?query=657ab63e-664a-4960-ada7-dcc8032c2a65).

Programming courses are in **bold**, with course codes linked to syllabi.

| Year | Period | Course code | Course | Taught by |
| ---: | ---: | :--- | :--- | :--- |
| 1 | 1 | [5SD816] | **[Introduction to C++ for Game Developers](#introduction-to-c-for-game-developers)** | [Soraya], [Felix], [Dace] |
| 1 | 2 | [5SD817] | **2D Game Programming with C++** | [Felix], [Dace] |
| 1 | 3 | [5SD901] | **Linear Algebra, Trigonometry and Geometry** | [Eliel] |
| 1 | 4 | [5SD071] | Arcade Games ([showcase ↗][arcade-showcase]) | (most of the department) |
| 2 | 1 | [5SD820] | **[Scalable Game Worlds in C++](#scalable-game-worlds-in-c)** | [Ulf] |
| 2 | 2 | [5SD821] | **Data Driven Graphics and Game Programming** | [Soraya], [Tommi] |
| 2 | 3 | [5SD822] | **[Practical Game AI](#practical-game-ai)** | [Soraya], [Eliel], [Ulf] |
| 2 | 4 | [5SD075] | Vertical Slice ([showcase ↗][vertical-showcase]) | (most of the department) |
| 3 | 1 | | [Elective courses](#elective-programming-courses) | |
| 3 | 2 | | [Elective courses](#elective-programming-courses) | |
| 3 | 3 | [5SD069] | Theory & Method + elective course | (most of the department) |
| 3 | 4 | [5SD034] | Bachelor Thesis ([showcase ↗][thesis-showcase]) | (most of the department) |

### Elective programming courses

| Period | Course code | Course | Taught by |
| ---: | :--- | :--- | :--- |
| 1 | [5SD808] | **Network Programming for Games 1** | [Tommi] |
| 2 | [5SD818] | **[Modern C++ Best Practices](#modern-c-best-practices)** | [Ulf] |
| 3 | [5SD809] | **Artificial Intelligence for Game Programming 1** | [Mikael] |
| 4 | [5SD810] | **Artificial Intelligence for Game Programming 2** | [Mikael] |
| 1 (former) | [5SD819] | **[Introduction to Game Development for Android](#introduction-to-game-development-for-android)** | [Ulf] |

## Teaching materials

### Introduction to C++ for Game Developers

First-year students’ first course in C++. They learn how a program uses memory, from scope and the stack to object lifetimes, and model simple games with their own encapsulated types and the standard library’s containers and algorithms. From the start, they use the debugger to inspect the state of their running programs.


| Project | What I use it to teach |
| --- | --- |
| [Breakout lab](https://github.com/ulfben/breakout-lab-2025) | Using C++ types to model balls, paddles and bricks, and organising their behaviour in a simple game loop. |

### Scalable Game Worlds in C++

Second-year students move from games with a handful of objects to worlds with thousands. Working in one evolving codebase, they build camera culling, spatial partitioning, entity management and collision, and use observable problems and measurements to justify their choice of data structures and C++ features.

![Lecture illustration of three bombs triggering a chain reaction](assets/kotte-chain-reaction.gif)

*From the introductory lecture. One gameplay event triggers further events, so their order and the lifetime of the entities involved matter.*

| Project | What I use it to teach |
| --- | --- |
| [Kotte and the Bomberman assignment](https://github.com/ulfben/kotte/blob/master/TEACHING.md) | A small C++26 and raylib engine that each student turns into their own Bomberman-style game. The open-ended assignment lets them choose features such as chain reactions, power-ups and new enemy types. Every new rule interacts with the existing ones, giving students architectural decisions to make, verify and defend. |

### Practical Game AI

Students build complete game agents that sense their environment, make decisions and act on them. Along the way, they implement steering, pathfinding, state machines and behaviour trees, and compare architectures ranging from the sense–decide–act cycle to GOAP.


![Behaviour tree demo: a guard and a hungry patrolling agent, with the running tree drawn beside them](assets/behavior-trees.gif)

*One enemy guards the food while a patrolling agent’s hunger occasionally drives it towards it. The running behaviour tree on the left shows the decision hierarchy.*

| Project | What I use it to teach |
| --- | --- |
| [Flocking and steering](https://github.com/ulfben/boids_workshop) | How individual steering behaviours combine into flocking, and how environment interactions and performance affect the result. The demo builds up through six tagged stages, from basic movement to spatial partitioning. |
| [Behaviour tree workshop](https://github.com/ulfben/behavior_trees) | Building a mental model of a running AI by tracing its behaviour tree in the debugger, frame by frame. |

### Modern C++ Best Practices

A course about becoming a better developer in any language, taught in C++ to students who already think they know it. :) The workshops focus on problems that carry over between languages: designing APIs that are hard to misuse, expressing intent with named algorithms and custom types, error-handling strategies, and checking work with tests and static analysis.


| Project | What I use it to teach |
| --- | --- |
| [Algorithms workshop](https://github.com/ulfben/algorithms-workshop) | Reading loops in game code, expressing their intent with standard algorithms and checking that behaviour stays the same. |
| [Error handling workshop](https://github.com/ulfben/error-handling-workshop) | Designing an error-handling policy for a game configuration loader, from classifying failures to deciding how the caller responds. |
| [RAII and container workshop](https://github.com/ulfben/ModernCPP-RAII-Container-Workshop) | How ownership, move semantics and exception safety shape a type. The reference implementation shows how a resource manager grows into a small container usable with standard algorithms. |
| [Snake refactoring workshop](https://github.com/ulfben/snake-refactoring-workshop) | Reviewing and improving an existing game while preserving its behaviour. The workshop uses a Snake clone originally written by a first-year student. |
| [Rabin profiler workshop](https://github.com/ulfben/rabin-profiler-workshop) | Evaluating an existing C API, identifying its design trade-offs and deciding what should change when modernising it in C++. Based on Steve Rabin’s profiler from *Game Programming Gems (2000)*. |

### Introduction to Game Development for Android

From 2017 to 2025 I taught game development in Kotlin on the Android platform, an online elective course that is no longer offered. Students learned the platform and game programming at the same time: each week they coded along with my process videos as I built the next step of a shared game, then extended that game into their own for an assessed assignment. The [course repository](https://github.com/ulfben/intro-to-android-game-development) keeps each game's step-by-step history, the articles that explained each step, and the assignment briefs.

![An Asteroids clone in wireframe: the ship shoots, and asteroids turn red while they collide](assets/android-asteroids-collision.gif)

*From the OpenGL module: a simple Asteroids clone with vertex-accurate collision detection.*

| Project | What I used it to teach |
| --- | --- |
| [Space Shooter](https://github.com/ulfben/intro-to-android-game-development/tree/main/spaceshooter) | A game loop, entities and collision, and an orientation to the whole Android platform: activities and their lifecycle, resources, intents, touch input, sound and saved data, and a `SurfaceView` with its own game thread. |
| [Platformer](https://github.com/ulfben/intro-to-android-game-development/tree/main/platformer) | World units, a tile-based level, a camera with culling and AABB collision response, while working within a device's limits: memory-aware bitmap loading, immersive fullscreen, and input from touch, controllers and the accelerometer. |
| [Asteroids](https://github.com/ulfben/intro-to-android-game-development/tree/main/asteroids) | Hardware-accelerated rendering with OpenGL ES 2.0: shaders, projection and camera matrices, generated vector meshes and polygon collision. This module was taught until 2021. |

[5SD816]: https://www.uu.se/en/study/syllabus?query=a8f8f867-0d66-11f1-bf4f-d64a1a1d4914
[5SD817]: https://www.uu.se/en/study/syllabus?query=51135
[5SD901]: https://www.uu.se/en/study/syllabus?query=2f543132-bba5-11f0-953d-cdfbd18d49f3
[5SD071]: https://www.uu.se/en/study/syllabus?query=9157dd06-a5ba-11f0-8e06-8e0c8088416e
[5SD820]: https://www.uu.se/en/study/syllabus?query=6751b031-a906-11f0-b7df-f9101f074b4e
[5SD821]: https://www.uu.se/en/study/syllabus?query=0d7a07e3-aa97-11f0-b7df-f9101f074b4e
[5SD822]: https://www.uu.se/en/study/syllabus?query=b1023db0-a905-11f0-b7df-f9101f074b4e
[5SD075]: https://www.uu.se/en/study/syllabus?query=46110
[5SD069]: https://www.uu.se/en/study/syllabus?query=50661
[5SD034]: https://www.uu.se/en/study/syllabus?query=46115
[5SD808]: https://www.uu.se/en/study/syllabus?query=35590
[5SD818]: https://www.uu.se/en/study/syllabus?query=51136
[5SD809]: https://www.uu.se/en/study/syllabus?query=39181
[5SD810]: https://www.uu.se/en/study/syllabus?query=39185
[5SD819]: https://www.uu.se/en/study/syllabus?query=51310
[arcade-showcase]: https://game.speldesign.uu.se/cat/projects/arcade-games/
[vertical-showcase]: https://game.speldesign.uu.se/tag/2nd-year/
[thesis-showcase]: https://game.speldesign.uu.se/tag/thesis-project/
[Ulf]: https://www.uu.se/en/contact-and-organisation/staff?query=N12-2450
[Soraya]: https://www.uu.se/en/contact-and-organisation/staff?query=N19-2906
[Felix]: https://www.uu.se/en/contact-and-organisation/staff?query=N26-1457
[Dace]: https://www.uu.se/en/contact-and-organisation/staff?query=N24-1633
[Tommi]: https://www.uu.se/en/contact-and-organisation/staff?query=N12-2465
[Eliel]: https://www.uu.se/en/contact-and-organisation/staff?query=N20-1635
[Mikael]: https://www.uu.se/en/contact-and-organisation/staff?query=N12-2423
