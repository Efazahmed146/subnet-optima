# SubNet-Optima

**VLSM, IP Waste & Broadcast Congestion Risk Simulator**

SubNet-Optima is an interactive, single-file IPv4 subnetting tool that splits a base CIDR network into right-sized subnets using Variable Length Subnet Masking (VLSM). Designed for network engineers, students, and lab demos, it visualizes address space allocation, highlights wasted IP capacity, estimates broadcast congestion risk, and calculates minimal CIDR route summaries in real time.

## Features

- **Real-Time VLSM Allocation:** Automatically sorts team requirements largest-first to prevent alignment gaps, calculates network IDs, usable host ranges, subnet masks, broadcast addresses, and spare capacity.
- **Interactive Address Space Bar:** Visualizes how the base CIDR block is divided across teams and free space, with click-to-inspect boundary notes and a "Zoom to used space" toggle.
- **IP Waste & Capacity Insights:** Tracks overall utilization and per-subnet spare addresses, plus exact boundary alerts showing how many more devices fit before stepping up to the next prefix size.
- **Broadcast Congestion Risk Heuristic:** Evaluates subnet sizes, total host load, and largest-team concentration on a 0–100 scale (`Low`, `Moderate`, `High`) to flag oversized broadcast domains.
- **Route Summarization:** Computes the exact minimal CIDR cover and single supernet prefix to simplify router tables.
- **Built-In Scenarios & Local Draft Memory:** Includes three ready-to-explore presets (*Balanced Office LAN*, *Over-Sized Broadcast Risk*, and *IP Waste Mistake Demo*) with automatic `localStorage` draft saving and one-click reset.
- **Export & Accessibility:** One-click plain-text **Copy Subnet Plan** export, host count steppers (`−` / `+`), dark/light theme toggle, responsive mobile layout, and a 7-step interactive **Guided Tour**.

## How to Run

No build tools, dependencies, or server setup required:

1. Download or clone this repository.
2. Open `index.html` in any modern web browser (or visit the live GitHub Pages URL).

## Built With

- Vanilla HTML5, CSS3, and JavaScript (zero external dependencies)
- Built with AI assistance (Claude). Please verify all network calculations independently before production deployment.
