# **Decaligo Consilideon:** Project 0 *Initiation*

## Modeling Projectile Motion

Welcome to the first project of the *"Decaligo Consilideon" engineering journal:* a technical informal database for the "Dark Science" guild.

* * *

### Problem Statement:

The purpose of this project is to establish a trajectory modeling algorithm for atmospheric projectile motion. Doing so will provide solutions for various personal, guild, and 3rd party projects that need terminal based projectile motion modeling.

### Objectives:

- [ ] Analyze an introductory model
- [ ] Design & analyze various launcher designs
- [ ] Design & analyze various projectile body shapes
- [ ] Design & simulate a working prototype
- [ ] Construct & test a physical prototype

### Motivation:

Comprehension of this series of experiments, their setup processes, and the theory behind them serves as an excellent segway for understanding the engineering, physics, and mathematics for mechatronic invention and design. This is meant to act as an introduction for converging the science of multiple branches of physics.

### Methodology:

1.  Theoretical analysis done on paper employing mathematics, hand sketches, and scientific principles.
2.  Theoretical research & feasibility analysis confirmed via literature review.
3.  Program & simulate via GNU Octave.
4.  Define systems & properties, then create WBS (work breakdown structure).
5.  Reiterate <u>steps 1-4</u> for each subsystem/module.
6.  Model & test everything in CAD, 3D printing pretotypes as needed.
7.  Risk analysis & test plan.
8.  Prototype.
9.  Finalize formal documentation.
10. Presentation.

```mermaid
graph TB
    subgraph Phase 1: Theory & Design
        0[[<b>0</b> - Initiate Project]]
        0 --> 1[<b>1</b> - Informal Analysis]
        1 --> 2(<b>2</b> - Feasibility & Literature Review)
            2 --> 3(<b>3</b> - GNU Octave)
            2 --> 4(<b>4</b> - Define Specifications)
    end
    subgraph Phase 2: Virtual Testing & Development
        3 --> 5
        4 --> 5
        5(<b>5</b> - <u>Reiterate</u> for each system) --> 1
        5 <--> 6[<b>6</b> - CAD]
        6 --> 7[<b>7</b> - Risk Analysis & Test Plan]
    end
    subgraph Phase 3: Prototyping & Documentation
        7 --> 8[<b>8</b> - Prototype]
        2 --> 9[<b>9</b> - Formal Analysis]
        8 --> 10[<b>10</b> - Presentation]
        8 --> 6
        9 --> 10
    end
```

The above flowchart, derived from the methodology, serves as the base template for the ever-evolving procedure visualized as the *work breakdown structure (WBS)* for the project. The WBS, depicted below, is updated as the project progresses up until completion. With each update, new action items may be added to the project backlog on its respective Kanban board.

&nbsp;

# Project WBS

```mermaid
graph LR
    0[<h1>Decaligo Consilideon Project 0 WBS: Projectile Motion</h1>] --> 0.0(<h2><b>0.0</b> - Initiation</h2>)
    0.0 --> 0.0.0(Theory Introduction)
    0.0 ---> 0.0.1([<b>0.0.1</b> - Draft Initiation Abstract])
    0.0 --> 0.0.2([<b>0.0.2</b> - Define Systems & Properties])
    style 0.0.1 fill:#C2FFF0, color:#000000
    style 0.0.2 fill:#C2FFF0, color:#000000

    %% 0.0.0 - Theory Introduction
    0.0.0 --> 0.0.0a([<b>0.0.0a</b> - Problem Statement])
    0.0.0 --> 0.0.0b([<b>0.0.0b</b> - Ini. Trial 0])
    %%0.0.0 --> 0.0.0c([<b>0.0.0c</b> - Ini. Trial 1])
    0.0.0b --> 0.0.0c([<b>0.0.0c</b> - Ini. Trial 1])
    0.0.0c --> 0.0.0d([<b>0.0.0d</b> - Ini. Trial 2])
    style 0.0.0a fill:#C2FFF0, color:#000000
    style 0.0.0b fill:#C2FFF0, color:#000000
    style 0.0.0c fill:#FFD9BE, color:#000000
    style 0.0.0d fill:#FFD9BE, color:#000000

    %% 0.1 - Trajectory Mapping
    0 --> 0.1(<h2><b>0.1</b> - Trajectory Mapping</h>)
    %%0.0 --> 0.0.0c
    %%0(Complete Ini. Trial 1)
    0.1 --> 0.1.1{{<b>0.1.1</b> - Review Lift & Drag}}
    0.1 ----> 0.1.2[<b>0.1.2</b>  - Informal Analysis for Trajectory]
    0.1 ----------> 0.1.3[<b>0.1.3</b> - Formal Analysis for Trajectory]
    style 0.1.1 fill:#C2FFF0, color:#000000
    style 0.1.2 fill:#FFD9BE, color:#000000
    style 0.1.3 fill:#FFD9BE, color:#000000
    
    %% 0.2 - Projectile Body
    0 --> 0.2(<h2><b>0.2</b> - Projectile Body Design</h2>)
    0.2 --> 0.2.0{{<b>0.2.0</b> - Review Fluid Mechanics}}
    0.2 --> 0.2.1{{<b>0.2.1</b> - Review Aerodynamic Bodies}}
    0.2 ---> 0.2.2[<b>0.2.2</b> - Informal Analysis for Lift, Drag, & Friction]
    0.2 -------> 0.2.3[<b>0.2.3</b> - Formal Analysis for Lift, Drag, & Friction]
    style 0.2.0 fill:#C2FFF0, color:#000000
    style 0.2.1 fill:#C2FFF0, color:#000000
    style 0.2.2 fill:#FFD60A, color:#000000
    style 0.2.3 fill:#FFD9BE, color:#000000
    
    %% 0.3 - Launcher Apparatus
    0 --> 0.3(<h2><b>0.3</b> - Launcher Design</h>)
    0.3 --> 0.3.0a{{<b>0.3.0a</b> - Review Work-Energy}}
    0.3 ---> 0.3.0b{{<b>0.3.0b</b> - Review Impulse-Momentum}}
    0.3 --> 0.3.1(Review Launch Actuators)
        0.3.1 --> 0.3.1a([<b>0.3.1a</b> - Thrust Plate])
            0.3.1a --> 0.3.1a.0{{Force/Area}}
            0.3.1a --> 0.3.1a.1{{<b>0.3.0a</b>}}
        0.3.1 --> 0.3.1b([<b>0.3.1b</b> - Guide Rail])
            0.3.1b --> 0.3.1b.0{{Review Angular Dynamics}}
            0.3.1a --> 0.3.1b.0
        0.3.1 --> 0.3.1c([<b>0.3.1c</b> - Friction])
        0.3.1 --> 0.3.1d([<b>0.3.1d</b> - Power Sources])
        0.3.1 --> 0.3.1e([<b>0.3.1e</b> - Launching Motion])
        0.3.1 --> 0.3.1f([<b>0.3.1f</b> - Initial Drag])
    0.3 ---> 0.3.4([<b>0.3.4</b> - Launch Module Design Specifications])
    0.3 ---> 0.3.2[<b>0.3.2</b> - Informal Analysis for Launcher]
    0.3 -----> 0.3.3[<b>0.3.3</b> - Formal Analysis for Launcher]
    0.3.0a --> 0.0.0d
    style 0.3.0a fill:#C2FFF0, color:#000000
    style 0.3.0b fill:#C2FFF0, color:#000000
    style 0.3.1a fill:#FFD9BE, color:#000000
    style 0.3.1b fill:#FFD9BE, color:#000000
    style 0.3.1c fill:#FFD9BE, color:#000000
    style 0.3.1d fill:#FFD9BE, color:#000000
    style 0.3.1e fill:#FFD9BE, color:#000000
    style 0.3.1f fill:#FFD9BE, color:#000000
    style 0.3.2 fill:#FFD9BE, color:#000000
    style 0.3.3 fill:#FFD9BE, color:#000000
    style 0.3.4 fill:#FFD9BE, color:#000000
    
    %% vT0 - Virtual Trial 0: Launch & Trajectory of sphere with real time Lift & Drag
        0.0.2 ------> vT0[<h3><b>vT0</b> - Virtual Trial 0</h3>]
        0.1.1 --> vT0
        0.0.0d --> vT0
        0.2.0 -----> vT0
        0.2.1 -----> vT0
    vT0 --> vT0.0([Simulate Sphere Aerodynamics])
    vT0 --> vT0.1([Simulate Launcher Modules])
    vT0.0 --> vT0.2([Trajectory Mapping With Aerodynamics])
    
    %% vT1 - Virtual Trial 1: Simulating the collision point time and location
        vT0 ---> vT1[<h3><b>vT1</b> - Virtual Trial 1</h3>]
        0.3.0b --> vT1
    vT1 --> vT1.0([Simulate Targeting System])
    
    %% 0.4 - CAD
        0 ------> 0.4(<h2><b>0.4</b> - CAD</h>)
        0.1.2 ------> 0.4
        0.2.2 ------> 0.4
        0.3.2 ------> 0.4
    
    %% 0.5 - Control System
        0 ----> 0.5(<h2><b>0.5</b> - Control System</h2>)
        0.1.3 ----> 0.5
        0.2.3 ----> 0.5
        0.3.3 ----> 0.5
    
    %% 0.6 - Documentation
    0 --> 0.6(<h2><b>0.6</b> - Documentation</h2>)
    0.6 --> 0.6.0[(Decaligo Consilideon)]
        0.6.0 --> 0.6.0a([Project Proposal])
            0.6.0a --> 0.6.0a.0[[<b>0.0</b> - Ini.]]
        0.6.0 ---> 0.6.0b([Feasibility Study])
        0.6.0 --> 0.6.0c([Requirement Specifications])
            0.6.0c --> 0.6.0a.0[[<b>0.0</b> - Ini.]]
        0.6.0 --> 0.6.0d([Literature Review])
        0.6.0 ---> 0.6.0z[[Informal Analysis]]
    0.6 --> 0.6.1(Repository)
        0.6.1 --> 0.6.1a[(GitHub)]
            0.6.1a --> 0.6.1a.0[(Project Wiki)]
        0.6.1 --> 0.6.1b([WBS])
        0.6.1 --> 0.6.1c([Command Center])
            0.6.1c --> 0.6.1c.0[(Trello)]
        0.6.1 -->0.6.1d([CAD Directory])
            0.6.1d -->0.6.1d.0[(<b>0.6.1d.0</b> - Options?)]
        0.6.1 --> 0.6.1e[[<b>0.6.1e</b> - Backup System]]
        0.6.1 -------> 0.6.1f[[<b>0.6.1f</b> - Version Control]]
    0.6 ------> 0.6.2[[Formal Analysis]]
    0.6 ----> 0.6.3[(<h3>PDF Project Report</h3>)]
    style 0.6.0a fill:#C2FFF0, color:#000000
    style 0.6.0b fill:#C2FFF0, color:#000000
    style 0.6.0c fill:#C2FFF0, color:#000000
    style 0.6.0d fill:#C2FFF0, color:#000000
    style 0.6.1d.0 fill:#FFD9BE, color:#000000
    
    %% 0.7 - Prototype
    0 -----> 0.7(<h2><b>0.7</b> - Prototype</h2>)
    
    %% 0.8 - Presentation
    0 ----------> 0.8(<h2><b>0.8</b> - Presentation</h2>)
```

&nbsp;

# Governing Concepts

## Dynamics

- Prerequisites: algebra, trigonometry, and calculus
- Newton's Laws (Lagrangian perspective)
- Kinematics: *describe <u>how</u> objects move*
- Kinetics: *describe <u>why</u> objects move*

### Equations:

- $\vec{F} = m\vec{a}$
- $F = \sqrt{F_x^2+F_y^2+F_z^2}$
- $a_x = \ddot{x} = \frac{dv_x}{dt}$
- $v_x = \dot{x} = \frac{dx}{dt}$

&nbsp;

## Work-Energy Principle

- Conservative vs Nonconservative systems

### Equations:

- $W = \int_{r_1}^{r_2}\vec{F}\cdot d\vec{r}$
- $E = K + U$
- $K = \frac{1}{2}mv^2$
- $U_g = mgy$
- $P = \frac{dE}{dt} = \frac{dW}{dt} = \vec{F}\cdot\vec{v}$

&nbsp;

## Impulse-Momentum Principle

- Impulse is the change in momentum

### Equations:

- $\vec{I} = \Delta\vec{p} = \vec{F}\cdot\,dt$

&nbsp;

## Air Resistance

- Drag opposes motion
- Horizontal lift opposes gravity
- Originally derived from fluid mechanics

### Equations:

- $F_D = \frac{1}{2}\rho_{\infty} v_{\infty}^2 A_{front} C_D$
- $F_L = \frac{1}{2}\rho_{\infty} v_{\infty}^2 A_{wing} C_L$

&nbsp;

## Fluid Mechanics

- Prerequisite: introductory thermodynamics
- Ideal gas law
- Control volume analysis (Eulerian perspective)
- Reynold's Transport Theorem

### Equations:

- $\rho = \frac{PM}{RT}$

&nbsp;