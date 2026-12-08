# Smart Campus Parcel Collection & Delivery System (C++ Data Structures)

A modular C++14 command-line system engineered at **Asia Pacific University of Technology & Innovation (APU)** (Data Structures — Part 2) to manage end-to-end university campus parcel operations—from intake and active collection queues to counter resource allocation, stack-based activity logs, and Binary Search Tree (BST) parcel categorization.

---

## 🎥 60-Second Demo Video & Screenshots

> **Demo Video (60s Walkthrough):** `[Insert 60-Second Demo Video Link (YouTube / Loom / GitHub Asset) Here]`

| Integrated 5-Module Main Menu | Task 5: BST 2D Tree Hierarchy | Queue & Activity Log Workflows |
| :---: | :---: | :---: |
| `![Main Menu](docs/screenshots/parcel-main-menu.png)` | `![BST Visualization](docs/screenshots/bst-tree-shape.png)` | `![Service Queue](docs/screenshots/service-queue.png)` |

*(Replace placeholder paths above with terminal screenshots under `docs/screenshots/`.)*

---

## 📌 Overview

University mailrooms handle high daily volumes of student and staff deliveries across multiple parcel categories and lifecycle states. The **Smart Campus Parcel Collection & Delivery System** unifies five specialized C++ data-structure subsystems behind a single interactive console workflow (`main.cpp`), sharing strongly typed `Parcel`, `ParcelType`, and `ParcelStatus` models (`parcel.cpp`).

### Shared Domain Enumerations (`parcel.cpp`)
- **Parcel Categories (`ParcelType`):** `DOCUMENT`, `ELECTRONIC`, `FRAGILE_GOODS`, `GENERAL_PARCEL`
- **Lifecycle States (`ParcelStatus`):** `ORDERED`, `SHIPPED`, `DELIVERED`, `COLLECTED`, `RETURNED`, `CANCELLED`, `ON_HOLD`

---

## ✨ Key Features & 5-Subsystem Architecture

1. **Task 1 — Parcel Intake, Sorting & Processing (`task1.cpp`, `tree.cpp`):**
   - Registers incoming campus parcels, maintains core parcel storage, and supports structured sorting and lookup routines.
2. **Task 2 — Parcel Service & Collection Queue Management (`task2/`):**
   - Custom **Queue** implementation (`queue.cpp`) managing active student parcel collection requests (`createServiceRequest.cpp`, `updateServiceRequest.cpp`, `maintainActiveRequests.cpp`, `serviceMenu.cpp`).
3. **Task 3 — Collection Counter & Delivery Resource Management (`task3/`):**
   - Allocates and tracks mailroom counter slots and campus delivery resources (`resourceTask3.hpp`, `resourceTask3.cpp`, `resourceTask3Menu.cpp`).
4. **Task 4 — Parcel Activity & Record Management (`task4/`):**
   - Custom **Stack** implementation (`activity-management-stack.cpp`, `ui.cpp`) recording LIFO parcel status transitions and operational audit history.
5. **Task 5 — Parcel Category Organisation Module (`task5/` — Custom Binary Search Tree):**
   - Implements `ParcelCategoryTree` (`ParcelCategoryTree.hpp`, `ParcelCategoryTree.cpp`, `ui.cpp`), a custom **Binary Search Tree (BST)** keyed by `parcelID`:
     - **Full BST CRUD:** `insert`, `searchById` (`O(log N)` average), `update`, and `remove` (handling leaf, single-child, and two-child in-order successor deletion).
     - **Multi-Criteria Filtering & Traversal:** Sorted in-order traversal (`displayAll`), `searchByCategory`, and `searchByStatus`.
     - **2D Visual Tree Renderer (`displayTreeShape`):** Prints the live parent/left-child/right-child BST topology directly in the console, alongside a built-in APU campus sample data loader and `validateParcelData` checks.

---

## 🛠️ Tech Stack

- **Language:** C++14 (`100%`)
- **Data Structures Implemented:** Binary Search Trees (BST), FIFO Queues, LIFO Stacks, Dynamic Records & Custom Node Pointers
- **Compiler & Tooling:** MinGW GCC (`g++`), Visual Studio Code (`.vscode/tasks.json`), Git & GitHub

---

## 📂 Repository Structure

```text
DSTR-GROUP-ASSIGNMENT-PART-2/
├── task2/                         # Queue-based Parcel Service & Collection Module
│   ├── createServiceRequest.cpp
│   ├── maintainActiveRequests.cpp
│   ├── queue.cpp
│   ├── serviceMenu.cpp
│   └── updateServiceRequest.cpp
├── task3/                         # Collection Counter & Delivery Resource Module
│   ├── resourceTask3.hpp
│   ├── resourceTask3.cpp
│   └── resourceTask3Menu.cpp
├── task4/                         # Stack-based Parcel Activity & Audit Module
│   ├── activity-management-stack.cpp
│   └── ui.cpp
├── task5/                         # BST-based Parcel Category Organisation Module
│   ├── ParcelCategoryTree.hpp
│   ├── ParcelCategoryTree.cpp
│   └── ui.cpp
├── parcel.cpp                     # Shared Parcel struct, ParcelType & ParcelStatus enums
├── tree.cpp                       # Shared tree node structures
├── task1.cpp                      # Parcel Intake, Sorting & Processing Module
└── main.cpp                       # Unified entry point dispatching Tasks 1–5
```

---

## 🚀 Setup & Run Instructions

### Prerequisites
- A C++14-compatible compiler such as **MinGW-w64 GCC (`g++`)** on Windows or `g++` / `clang++` on Linux/macOS.

### 1. Clone the Repository
```bash
git clone https://github.com/Stephord06/DSTR-GROUP-ASSIGNMENT-PART-2.git
cd DSTR-GROUP-ASSIGNMENT-PART-2
```

### 2. Compile (`main.cpp` Single Translation Unit)
`main.cpp` directly `#include`s the subsystem source files (matching `.vscode/tasks.json`), so compile `main.cpp` directly rather than passing `*.cpp` together:

```bash
g++ -std=c++14 -g main.cpp -o parcel_system
```

### 3. Run the Application
**Windows (PowerShell / CMD):**
```powershell
.\parcel_system.exe
```

**Linux / macOS:**
```bash
./parcel_system
```

> **Quick Demo Tip:** Launch the binary, enter **`5`** for *Parcel Category Organization Module*, press **`9`** to load the 5 sample APU campus parcels (rooted at Parcel ID `503`), and press **`6`** to inspect the 2D Binary Search Tree hierarchy.

---

## 👥 Contributors

- **[@Bronouman](https://github.com/Bronouman)**
- **[@Malek-Khaled](https://github.com/Malek-Khaled)**
- **[@Stephord06](https://github.com/Stephord06)**
- **[@chownm](https://github.com/chownm)**
- **[@LHM2006](https://github.com/LHM2006)** (Lee Han Ming — Task 5 `ParcelCategoryTree` Binary Search Tree engine & console UI, `ParcelType`/`ParcelStatus` domain enum expansion, and unified `main.cpp` 5-module integration)
