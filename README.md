# TaskFlow

TaskFlow is a responsive, accessible task-management interface for reviewing work, organizing responsibilities, and planning daily priorities.

![TaskFlow desktop preview](screenshots/desktop-view.png)

## Overview

TaskFlow presents personal and work tasks in a focused dashboard. It includes task summaries, a task-entry interface, category cards, search controls, and a responsive task table that adapts from desktop rows to mobile-friendly cards.

## Features

- Dashboard totals for total, completed, pending, and overdue tasks
- Task creation fields for title, description, due date, priority, category, status, and reminders
- Task views with priority and status indicators
- Search and filter controls for task name, category, and status
- Personal, education, work, health, and other task categories
- Responsive layouts for mobile, tablet, and desktop
- Semantic HTML, labeled form controls, keyboard focus states, and screen-reader labels

## Screenshots

| Desktop | Tablet | Mobile |
| --- | --- | --- |
| ![Desktop view](screenshots/desktop-view.png) | ![Tablet view](screenshots/tablet-view.png) | ![Mobile view](screenshots/mobile-view.png) |

## Technology

- HTML5
- CSS3
- No build tools or runtime dependencies

This repository is a static front-end prototype. It does not currently include JavaScript or a backend. Form submissions, edit/delete actions, search/filter controls, reminders, and checkbox state changes are visual interactions rather than persistent application behavior.

## Getting Started

### Prerequisites

A modern web browser is required. A local HTTP server is recommended for development.

### Run locally

```bash
git clone https://github.com/Ali-xcode/task-manager.git
cd task-manager
python -m http.server 8080
```

Open `http://localhost:8080` in your browser.

The application can also be used directly by opening `index.html`, but serving the project over HTTP provides the closest experience to production hosting.

## Project Structure

```text
task-manager/
├── index.html
├── css/
│   └── style.css
├── screenshots/
│   ├── desktop-view.png
│   ├── tablet-view.png
│   └── mobile-view.png
├── assets/
│   └── images/
└── README.md
```

## Browser Support

TaskFlow is intended for current versions of:

- Google Chrome
- Microsoft Edge
- Mozilla Firefox
- Apple Safari

## Deployment

Because the project contains only static assets, it can be deployed to any static web host, including GitHub Pages, Cloudflare Pages, Netlify, or an internal web server.

1. Publish the repository contents.
2. Configure the site entry point as `index.html`.
3. Use HTTPS and serve the repository root without URL rewriting.

## Accessibility

The interface uses semantic page regions, navigation labels, fieldset and legend groups, associated form labels, table column headers, and visible keyboard focus styles. The mobile task view preserves task labels through `data-label` attributes.

## Current Limitations

- Task data is hard-coded and is not persisted.
- Forms are not connected to a backend or data store.
- Search, filtering, editing, deletion, completion, and reminders do not execute application logic.
- Browser reloads restore the original interface and sample data.

## Roadmap

Potential production enhancements include:

- JavaScript state management and browser persistence
- CRUD operations for tasks
- Server-side storage and authentication
- Functional search and filtering
- Due-date notifications and reminder scheduling
- Automated accessibility and responsive-layout testing
- CI/CD and deployment automation

## Contributing

Contributions are welcome.

1. Create a focused feature or fix branch.
2. Keep changes compatible with the existing HTML and CSS structure.
3. Validate layouts at mobile, tablet, and desktop widths.
4. Preserve semantic markup and keyboard accessibility.
5. Submit a pull request with a clear description and screenshots when the UI changes.

## License

No license has been declared for this repository. Use, modification, and distribution rights should be confirmed with the repository owner.
