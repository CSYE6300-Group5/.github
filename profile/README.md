# Tower

**Tower is an air traffic control simulator you play in the browser.**

Aircraft appear on a live radar scope, and you keep them safely apart by typing clearances the way a real controller would:

```
DAL123 C 240     climb to flight level 240
JBU200 H 270     turn to heading 270
UAL300 S 210     slow to 210 knots
```

Every clearance is checked against what the aircraft is doing at that moment. Accepted clearances are logged and can be undone. If two aircraft get too close, the scope raises a conflict alert straight away.

## What you can do

- **Watch live traffic.** Arrivals, departures and overflights move on a radar scope that updates several times a second.
- **Issue clearances.** Climb, descend, turn, change speed, taxi and clear aircraft for takeoff.
- **Catch conflicts.** Get a warning when two aircraft are converging and a loss-of-separation alert when they're too close.
- **Control time.** Run the simulation at 1×, 4× or 8×, or pause it.
- **Play scenarios.** Choose from ready-made traffic scenarios, from a quiet morning to a head-on conflict drill.

## Repositories

| Repository | What's inside |
| --- | --- |
| [**tower-ui**](https://github.com/CSYE6300-Group5/tower-ui) | React web app: the radar scope, command bar, clearance log and alerts |
| [**tower-backend**](https://github.com/CSYE6300-Group5/tower-backend) | Spring Boot service: the simulation engine, clearance processing, conflict detection and persistence |
| [**tower-docs**](https://github.com/CSYE6300-Group5/tower-docs) | Architecture and design documentation |

## Built with

Java · Spring Boot · WebSocket (STOMP) · Spring Data JPA · SQLite · React · Vite · HTML Canvas · JUnit 5

## How it fits together

```mermaid
flowchart LR
    ui["tower-ui<br/>React radar scope"] -- "REST: clearances, sessions" --> be["tower-backend<br/>Spring Boot"]
    be -- "WebSocket: live tracks and alerts" --> ui
    be --> db[("SQLite")]
```

---

<sub>CSYE 6300 · Group 5 · Northeastern University</sub>
