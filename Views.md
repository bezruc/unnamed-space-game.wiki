This page describes each view in frontend part of the game. Views can be nested, in such case there will be section with Child views and further info.

# Lobby

## Description

Lobby view serves as the first point of contact with the user, offers controlls to manage existing sessions, create new ones or join existing ones.

## Requirements

- visiting MUST not interrupt or close ongoing game
- TBD

## Action flowchart
```mermaid
flowchart TD
    A([Visit Lobby view])
    B{Session count?}
    C[Render: CREATE and JOIN buttons center/center]
    D[Render: CREATE, JOIN buttons, sesisons table]
    
    E[Click: CREATE button]
    F[/Enter: new session name/]
    G[Open session detail<br/> RENDERs: players table, session details]
    
    H[Click: JOIN button]
    I[/Enter: existing session ID/]

    J[Click: DETAIL button on existing session]
    K{Is owner?}

    L0{Session phase?}
    Lnew[Render: START, CANCEL, CHANGE OWNER buttons]
    L[Render: OPEN, CANCEL, CHANGE OWNER buttons]
    LM[Render: LEAVE button]

    M0{Session phase?}
    M[Render: OPEN, LEAVE buttons]


    N[Click: CHANGE OWNER button]
    O[/Select: Player from lobby/]
    
    P[Click: LEAVE button]
    Q{Confirm}

    R[Click: OPEN button]
    subgraph START
        Rstart[Click: START button]
    end
    Rcancel[Click: CANCEL button]
    S[Check: current game state]
    T{Uncommited actions?}
    U{Confirm lose progress}


    Z([Visit Game view])

    A --> B
    B -->|0| C
    B -->|"&gt;0"| D
    
    C --> E
    D --> E
    C --> H
    D --> H
    
    subgraph CREATE
    E --> F
    end 
    F -->|with new session ID| G

    subgraph JOIN
    H --> I
    end 
    I -->|with existing session ID| G

    D --> J --> G
    G --> K
    K -->|Yes| L0
    L0 -->|NEW| Lnew
    L0 -->|LIVE| L
    L0 -->|COMPLETED &vert; CANCELED| LM


    K -->|No| M0
    M0 -->|LIVE| M
    M0 -->|NEW &vert; COMPLETED &vert; CANCELED| LM

    
    subgraph CHANGE OWNER
    N --> O
    end
    O  --> M
    M --> P
    subgraph LEAVE or CANCEL
    P --> Q
    Rcancel --> Q
    end
    Q -->|Yes| B
    Q -->|No| M

    Lnew --> Rstart --> Z
    Lnew -->  Rcancel
    Lnew --> N
    L --> R
    L --> Rcancel
    L --> N
    LM --> P
    M --> R
    subgraph OPEN
    R --> S --> T
    T --> |Yes| U
    end
    T --> |No| Z
    U --> |No| K
    U --> |Yes| Z
```

# Game

## Description

TBD

## Requirements

- TBD

## Action flowchart
```mermaid
flowchart TD
    A([Visit Game view])
```