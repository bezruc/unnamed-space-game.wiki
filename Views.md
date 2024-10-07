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

### Endpoints

#### GET /sessions

Returns all sessions for given user ID.

Request: `{ userId: int }`<br/>
Response: `Session[]`

#### POST /sessions

Create new session with given name, set given user Id as owner and first Player. Return new Session.

Request: `{ name: string, userId: int }`<br/>
Response: `new Session`

#### PUT /sessions/{id}/{action}

Used to join, change owner, start, cancel or leave session, depending on the action. 

##### Join

Returns 200 and joined session, 404 if not existent or 409 if user already in players.

Action: join<br/>
Request: `{ userId: int }`<br/>
Response: `200` and joined session, `404` if not existent or `409` if user already in players.

##### Change owner

Changes owner of the session, new must be player that's member of the session, can only be requested by the current owner.

Action: chown<br/>
Request: `{ userId: int, newOwnerId: int }`<br/>
Response: Returns `200`, `404` if player managed to leave before the request was sent.

##### Start

Puts session into LIVE phase, all players into PLAYING status.

Action: start<br/>
Request: `{ userId: int }`<br/>
Response: Returns `200` or `409` if not enough players.

##### Leave

Removes the player from the session, can be requested only by non-owners.

Action: leave<br/>
Request: `{ userId: int }`<br/>
Response: Returns `200`, `404` if player was kicked before the request was sent.

##### Cancel

Puts session into CANCELED phase. Can be requested only by owner.

Action: cancel<br/>
Request: `{ userId: int }`<br/>
Response: Returns `200` or `409` if session is already canceled or has been completed.

#### DELETE /sessions/{id}/player/{playerId}

Kick (delete) player from the session, can be requested only by owner.

Request: `{ userId: int }`<br/>
Response: Returns `200` or `404` if user already left before the request was sent.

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