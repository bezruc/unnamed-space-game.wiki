Description of top level data models used in frontend. Details are described using ERD (entity relationship diagram)

#Session

Used in: [Lobby view](https://github.com/bezruc/unnamed-space-game/wiki/Views#lobby)<br/>
Submodels: Player

## Operations

- created - in [Lobby view](https://github.com/bezruc/unnamed-space-game/wiki/Views#lobby)
- modified - when phase changes, player joins, player state changes, or ownership is transfered
- deleted - never, substitued by phase CANCELED, details can be seen in activity log

## ERD

One session contains one or more players.

```mermaid
erDiagram
    Session ||--|{ Player : contains
    Session {
        int id PK "can be guid or other alternative"
        string name
        datetime created
        enum phase "NEW|LIVE|COMPLETED|CANCELED"
        Player[] players
        string[] activityLog
    }
    Player {
        int id PK "can be guid or other alternative"
        string name
        string faction "allegiance, color or whatever"
        boolean isOwner "set to true on creation or ownership transfer"
        enum status "JOINED|PLAYING|ABANDONED"
    }

```

### Phase

Also called state, changed by actions made by owner or by all players abandoning the session.

```mermaid
stateDiagram
    [*] --> NEW
    NEW --> LIVE
    NEW --> CANCELED
    LIVE --> COMPLETED
    LIVE --> CANCELED
    COMPLETED --> [*]
    CANCELED --> [*]
```

### Player status

```mermaid
stateDiagram
    [*] --> JOINED
    JOINED --> PLAYING
    JOINED --> ABANDONED
    PLAYING --> ABANDONED
    ABANDONED --> [*]
```