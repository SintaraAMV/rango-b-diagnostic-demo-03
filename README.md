# Technical Diagnosis | TaskBoard

Independent synthetic diagnostic fixture, intentionally retaining the original incident. The source-level finding is that PUT /api/tasks/:id writes status and updated_at to SQLite but applies notes only to the in-memory task-list cache. A list can therefore show the new note while the detail/database still has the previous value. Restarting the process clears the cached appearance. The source is provided for diagnosis, not as a corrected production app. No new runtime test or repair is claimed here.

[Rango B evidence index](https://github.com/SintaraAMV/rango-b-hub) · [Sintara Studios technical services](https://sintara-studios.com/rango-b)

## Original technical documentation

Simple internal web application for tracking project tasks and notes.

## Features

- View list of projects
- View tasks for a project (status and notes)
- Open a task to see details and update status or notes
- Data is stored locally in a SQLite database

## Requirements

- Node.js 18 or higher
- npm

## Installation

```bash
npm install
```

## Running

```bash
npm start
```

Then open http://localhost:3000 in your browser.

The application will create `taskboard.db` on first run with sample projects and tasks.

## Usage

1. Select a project from the list.
2. Click a task to view and edit its status and notes.
3. Click Save changes.
4. Use the back buttons to navigate.

All data is synthetic and for demonstration.

## Notes

This is a small single-process application. Restarting the server reloads data from the database file.
