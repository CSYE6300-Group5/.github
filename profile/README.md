# Tower

**Tower is an air traffic control simulator you play in the browser.**

You are the controller at Boston Logan. Aircraft appear on a live radar scope, and you keep them safely apart and land them by typing clearances the way a real controller would:

```
DAL123 C 240      climb to flight level 240
JBU200 H 270      turn to heading 270
UAL300 S 210      slow to 210 knots
DAL88 HOLD BUZRD  hold at the BUZRD fix
UAL402 ILS 27     cleared ILS approach, runway 27
AAL31 GA          go around
BAW239 HO TWR     hand off to the tower
```

Every clearance is checked against what the aircraft is doing at that moment. If it can't be flown, it is rejected with the reason. Accepted clearances are logged and can be undone. If two aircraft get too close, the scope raises a conflict alert straight away.

## What you can do

- **Watch live traffic.** Arrivals, departures and overflights move on the radar scope, which updates several times a second. Switch between the approach (60 NM), tower (10 NM) and ground views.
- **Issue clearances.** Climb, descend, turn and change speed. Taxi and clear aircraft for takeoff. Hold them at a fix, clear them for an ILS or visual approach, send them around, or hand them off to another sector.
- **Land aircraft.** Aircraft join the final approach, follow the glidepath and touch down on runway 27. An approach that is too high close in goes around automatically.
- **Handle emergencies.** Medical, low-fuel and radio-failure emergencies change the squawk code and priority. An aircraft that has lost its radio stops answering clearances.
- **Sequence arrivals.** See the landing order with estimated times and delays. Switch between first come first served, minimum total delay and emergencies first.
- **Watch sector load.** Each airspace sector counts its traffic and raises an alert when it goes over capacity.
- **Fly real traffic.** Play a scripted scenario, a recorded hour around Boston, or a real snapshot of the traffic around Boston from the OpenSky Network.
- **Control time.** Run the simulation at 1×, 4× or 8×, or pause it.
- **Replay sessions.** Step through the radar snapshots of past sessions. Losses of separation are marked. A report lists every flight, conflict and clearance.

## Repositories

| Repository | What's inside |
| --- | --- |
| [**tower-ui**](https://github.com/CSYE6300-Group5/tower-ui) | React web app: radar, supervisor and replay pages, command bar, alerts and landing sequence |
| [**tower-backend**](https://github.com/CSYE6300-Group5/tower-backend) | Spring Boot service: simulation engine, approaches, clearance processing, conflict detection, sequencing, traffic feeds, scope rendering and persistence |
| [**tower-docs**](https://github.com/CSYE6300-Group5/tower-docs) | Architecture and design documentation, milestone reports and the project presentation |

## Built with

Java · Spring Boot · WebSocket (STOMP) · Spring Data JPA · SQLite · React · Vite · HTML Canvas · SVG · JUnit 5 · OpenSky Network data

## How it fits together

```mermaid
flowchart LR
    feeds["Traffic feeds<br/>scenarios · replay file · OpenSky snapshot"] --> be["tower-backend<br/>Spring Boot"]
    ui["tower-ui<br/>React"] -- "REST: clearances, sessions, supervisor" --> be
    be -- "WebSocket: radar frames, tracks, alerts, sequence" --> ui
    be --> db[("SQLite<br/>sessions, flights, snapshots")]
```

---

<sub>CSYE 6300 · Group 5 · Northeastern University · Traffic data: <a href="https://opensky-network.org">The OpenSky Network</a></sub>
