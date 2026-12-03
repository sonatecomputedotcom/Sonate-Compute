# Sonate Compute — full frontend V4

Static multi-page prototype: index.html (marketing + quick demo), console.html (persistent local compute sandbox), docs.html (architecture and integration notes). No build or package installation required.

## Run
Open index.html in a browser or run `python -m http.server 8080` in this directory and visit http://localhost:8080. Local storage is origin-specific. The console runs only while the page is open; persisted state resumes when reopened. Use one console tab at a time.

## GitHub Pages
Extract the ZIP contents into the repository root (index.html must be at root). Commit all files, then Settings > Pages > Deploy from a branch > main / root. No custom domain or contract address is included because none has been confirmed. Replace or add verified public links when provided.

## Simulation
All workers, prices, checkpoint state, progress, recovery and receipts are local illustrative simulations. No real GPU job, network monitoring, token, payment, or API is connected. Export JSON from the console. The architecture is proposed. Production requires a backend scheduler, worker agent, artifact storage, auth, verification, and audited settlement. See docs.html.

## Design
Rounded geometric grid, pink gradient and existing Sonate logo asset. Dark pink text is used for accessibility on light surfaces.

## V3 visual update
Capsule header, rounded action buttons, arrow-free labels, and official X link (https://x.com/SonateCompute). All compute functionality remains a local simulation.

## V4
Restores the How it works outlined capsule and adds an explicitly named destination section.
