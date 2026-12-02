# KPISklad — Warehouse Management System

A C# console application modeling an object-oriented Warehouse Management System (WMS), developed as a university project at Kyiv Polytechnic Institute (KPI). The system simulates hierarchical storage organization, cargo movement workflows, role-based worker operations, and transaction logging.

---

## Features

- **Hierarchical Storage Topology**: Models a multi-level physical warehouse structure (`Storage` → `Zone` → `Section` → `Rack` → `Shelf` → `Cell`) with coordinate-based addressing.
- **Role-Based Worker Management**: Separates warehouse responsibilities across specialized worker roles (`ArrivalManager`, `InnerManager`, `DepartureManager`).
- **Cargo Operations**: Supports incoming cargo placement, internal transfers between cells, and outgoing dispatch.
- **Audit & Transaction Logging**: Automatically generates structured transcripts (`ArrivalTranscript`, `InnerTranscript`, `RemovalTranscript`) recorded in a central `Log` for every warehouse operation.

---

## Project Architecture

```text
KPISklad/
├── CPI.csproj                  # .NET project configuration
├── Program.cs                  # Entry point and interactive console UI
├── StorageController.cs        # Core business logic coordinating workers, storage, and logs
├── Storage/                    # Spatial hierarchy and cargo entities
│   ├── IStorageContainer.cs    # Common interface for storage containers
│   ├── AbstractStorageArray.cs # Base collection logic for nested storage levels
│   ├── Storage.cs              # Top-level warehouse entity
│   ├── Zone.cs                 # Warehouse zone
│   ├── Section.cs              # Section within a zone
│   ├── Rack.cs                 # Rack within a section
│   ├── Shelf.cs                # Shelf within a rack
│   ├── Cell.cs                 # Terminal storage unit holding cargo
│   ├── Address.cs              # Coordinate/path representation for locating cells
│   └── Cargo.cs                # Cargo item model
├── Workers/                    # Role-based warehouse staff
│   ├── AbstractWorker.cs       # Base worker class
│   ├── ArrivalManager.cs       # Handles incoming cargo registration and placement
│   ├── InnerManager.cs         # Manages internal cargo relocation
│   └── DepartureManager.cs     # Handles cargo picking and dispatch
└── Transcript/                 # Operation records and history
    ├── AbstractTranscript.cs   # Base transaction record
    ├── ArrivalTranscript.cs    # Receipt record for incoming cargo
    ├── InnerTranscript.cs      # Record for internal warehouse transfers
    ├── RemovalTranscript.cs    # Dispatch record for outgoing cargo
    └── Log.cs                  # Central repository for operation transcripts
```
## Getting Started
### Prerequisites
- .NET SDK (6.0 or later recommended)
### Installation & Running
**Clone the repository:**
```
git clone [https://github.com/megatron443/kpisklad.git](https://github.com/megatron443/kpisklad.git)
cd kpisklad
```
**Build the project:**
- dotnet build CPI.csproj
**Run the application:**
- dotnet run --project CPI.csproj
**OOP Concepts Demonstrated**
- Inheritance & Polymorphism: Shared behavior abstracted into AbstractStorageArray, AbstractWorker, and AbstractTranscript, extended by concrete implementations.
- Composition: Nested storage containers (Storage through Cell) and StorageController orchestrating subsystem components.
- Interface Segregation: IStorageContainer defines a uniform contract across varying levels of the warehouse hierarchy.
