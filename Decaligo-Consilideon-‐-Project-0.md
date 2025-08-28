# <u>Decaligo Consilideon:</u> Project 0 *WBS*

```mermaid
graph LR
    A[Start] --> main

    subgraph main
        direction LR
        B --> C[decision]
        C --> D[Option A]
        C --> E[Option B]
    end

    E --> F[End];
    D --> F;

    0[Decaligo Consilideon Project 0 WBS: Projectile Motion] --> 0.0(Initiation)
    0.0 --> 0.0.0(Theory Introduction)
    0.0 ---> 0.0.1([0.0.1 - Draft Abstract])
    0.0 --> 0.0.2([0.0.2 - Define Systems & Properties])

    %% Theory Introduction
    0.0.0 --> 0.0.0a([0.0.0a - Problem Statement])
    0.0.0 --> 0.0.0b([0.0.0b - Ini. Trial 0])
    0.0.0 --> 0.0.0c([0.0.0c - Ini. Trial 1])
    0.1.0 ---> 0.0.0c
    0.0.0 ---> 0.0.0d([0.0.0d - Ini. Trial 2])

    %% Trajectory Mapping
    0 --> 0.1(Trajectory Mapping)
    0.1 ---> 0.1.0(Complete Ini. Trial 1)
    0.1 --> 0.1.1(Review Lift & Drag)
    0.1 --> 0.1.2(Informal Analysis)
    0.1 --> 0.1.3(Formal Analysis)
    
    %% Projectile Body
    0 --> 0.2(Projectile Body Design)
    0.2 --> 0.2.0(Review Fluid Mechanics)
    0.2 --> 0.2.1(Review Aerodynamic Bodies)
    0.2 --> 0.2.2(Informal Analysis)
    0.2 --> 0.2.3(Formal Analysis)
    
    %% Launcher Apparatus
    0 --> 0.3(Launcher Design)
    0.3 --> 0.3.0a(Review Work-Energy)
    0.3 --> 0.3.0b(Review Impulse-Momentum)
    0.3 --> 0.3.1(Review Launch Actuators)
    0.3 --> 0.3.2(Informal Analysis)
    0.3 --> 0.3.3(Formal Analysis)
    
    %% CAD
    0 ----> 0.4(CAD)