# ClubOS (COREX)

ClubOS (COREX) is a management system for PC gaming clubs. It brings the floor map, bookings, and gaming sessions into a browser-based dashboard for club staff. A Windows client provides the guest interface on each gaming PC, and the application server maintains the club's operational state.

## How a gaming session works

This is the intended workflow for a guest arriving at the club.

1. **Find a workstation.** The administrator opens the floor map to see which PCs are available or occupied. The dashboard also provides access to bookings so staff can account for reservations when choosing a seat.
2. **Manage the session.** The administrator selects a workstation and manages its gaming session through the dashboard. The server records the session and its association with the workstation, giving the dashboard and guest client a shared source for session state.
3. **Show the guest's session.** The Windows client displays the session state on the selected PC. Staff can follow the same session from the dashboard while the guest uses the workstation.
4. **Free the workstation.** When staff end the session, the server updates its state so the dashboard can reflect that the workstation is available again.

## Architecture

```mermaid
flowchart LR
    Admin["Web dashboard"] --- API["Application server"]
    Guest["Windows guest client"] --- API
    API --- DB["Data storage"]
```

| Component | Responsibility | Technologies |
| --- | --- | --- |
| Web dashboard | Gives staff a single view of the floor map, bookings, and gaming sessions. | HTML, CSS, JavaScript |
| Application server | Stores club and session state and exposes it to the dashboard and workstation client through the application API. | Python, FastAPI, SQLAlchemy, PostgreSQL |
| Windows client | Provides the guest-facing interface on a club workstation and displays information for that PC. | C#/.NET, WPF, C++ |

The server owns the session state. The dashboard uses that state to show what is happening across the club, while the Windows client uses it to give the guest a view of their workstation. This keeps the two interfaces focused on different tasks while referring to the same session.

## Development status

The project is in active development. The workflow above describes the intended end-to-end behavior. Windows integration and payment flows are still in development. This repository is the public project overview.
