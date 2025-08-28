# **Decaligo Consilideon:** Project 0 *WBS*

```mermaid
graph LR
    0[Decaligo Consilideon Project 0 WBS: Projectile Motion] --> 0.0(Initiation)
    0.0 --> 0.0.0(Theory Introduction)
    0.0 --> 0.0.1(Draft Abstract)
    0.0 --> 0.0.2(Define Systems & Properties)

    %% Theory Introduction
    0.0.0 --> 0.0.0a([0.0.0a - Problem Statement])
    0.0.0 --> 0.0.0b([0.0.0b - Ini. Trial 0])
    0.0.0 --> 0.0.0c([0.0.0c - Ini. Trial 1])
    0.1.0 --> 0.0.0c
    0.0.0 --> 0.0.0d([0.0.0d - Ini. Trial 2])

    %% Trajectory Mapping
    0 --> 0.1(Trajectory Mapping)
    0.1 --> 0.1.0(Complete Ini. Trial 1)
    0.1 --> 0.1.1(Review Lift & Drag)
    0.1 --> 0.1.2(Informal Analysis)
    0.1 --> 0.1.3(Formal Analysis)
    
    %% Projectile Body
    0 --> 0.2
    
    %% Launcher Apparatus
    0 --> 0.3
    
    %% CAD
    0 --> 0.4