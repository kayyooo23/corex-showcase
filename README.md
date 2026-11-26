# ClubOS (COREX)

ClubOS (COREX) is a management system for PC gaming clubs. It brings the floor map, bookings, and gaming sessions into a browser-based dashboard for club staff. A Windows client provides the guest interface on each gaming PC, and the application server maintains the club's operational state.

## How a gaming session works

This is the intended workflow for a guest arriving at the club.

1. **Find a workstation.** The administrator opens the floor map to see which PCs are available or occupied. The dashboard also provides access to bookings so staff can account for reservations when choosing a seat.
2. **Manage the session.** The administrator selects a workstation and manages its gaming session through the dashboard. The server records the session and its association with the workstation, giving the dashboard and guest client a shared source for session state.
3. **Show the guest's session.** The Windows client displays the session state on the selected PC. Staff can follow the same session from the dashboard while the guest uses the workstation.
4. **Free the workstation.** When staff end the session, the server updates its state so the dashboard can reflect that the workstation is available again.

## Architecture

The dashboard and the Windows guest client serve two different views of the club. Staff manage the floor from a browser, while the guest client displays the state of a single workstation. Both use the application server for session data.

```mermaid
flowchart LR
    Staff["Club staff"] --> Dashboard["Web dashboard"]
    Guest["Guest"] --> Windows["Windows guest interface"]
    Dashboard -->|"Read floor and booking state; manage sessions"| API["FastAPI application server"]
    Windows -->|"Read workstation session state"| API
    API <-->|"Read and persist club data"| DB[("PostgreSQL")]
```

### Component responsibilities

- **Web dashboard.** Gives staff a club-wide view of the floor map, workstation availability, and bookings. Staff select a workstation and use the dashboard to manage its gaming session. Built with HTML, CSS, and JavaScript.
- **Application server.** Exposes club and session data through the application API and handles session updates from the dashboard. It keeps the association between a session and its workstation so each interface can show the state relevant to it. Built with Python and FastAPI.
- **Persistence.** The application server uses SQLAlchemy and PostgreSQL to store club data, including workstations, bookings, and session state.
- **Windows guest client.** Shows the guest what is happening on their workstation. Its view is scoped to the PC in use, while the dashboard shows the broader club. The Windows stack includes C#/.NET, WPF, and C++.

### Session state across the interfaces

The sequence below illustrates the intended session flow. It shows the logical reads and updates between components.

```mermaid
sequenceDiagram
    participant D as Web dashboard
    participant A as Application server
    participant P as PostgreSQL
    participant W as Windows guest client

    D->>A: Load the floor view
    A->>P: Read workstations and session state
    P-->>A: Floor data
    A-->>D: Workstation availability

    D->>A: Start a session for the selected PC
    A->>P: Store the active session
    A-->>D: Updated session state

    W->>A: Read session state for this PC
    A-->>W: Active session

    D->>A: End the session
    A->>P: Store the completed session
    A-->>D: Updated workstation availability
    W->>A: Read updated session state
    A-->>W: Session ended
```

## Development status

The project is in active development. The workflow above describes the intended end-to-end behavior. Windows integration and payment flows are still in development. This repository is the public project overview.
