---
name: browser-automator
description: Autonomous browser task execution. Use for multi-step browser interactions like booking tickets, filling forms, or scraping data. Provides real-time status updates and execution traces.
---

# Browser Automator

This skill enables autonomous browser interactions for complex tasks. It manages a browser session, executes steps, and reports progress.

## Capabilities

1.  **Autonomous Navigation**: Searches, clicks, types, and navigates.
2.  **State Management**: Tracks current URL, page title, and last action.
3.  **Visual Verification**: Takes screenshots at critical steps (e.g., checkout).
4.  **Human-in-the-Loop**: Pauses for confirmation before sensitive actions (payment).

## Workflow

1.  **Goal Definition**: User provides a goal (e.g., "Book 2 tickets for Lakers vs Warriors").
2.  **Planning**: The agent breaks the goal into steps (Search -> Select -> Fill -> Confirm).
3.  **Execution Loop**:
    *   **Action**: Agent performs a browser action.
    *   **Update**: Agent writes status to `browser-trace.json` (for UI visibility).
    *   **Verify**: Agent checks if the step succeeded.
4.  **Completion**: Agent reports success or asks for help.

## Usage

**Start Task:**
`openclaw run browser-automator "Book tickets for [Event]"`

**Trace Output:**
The skill writes real-time updates to `browser-trace.json` in the workspace. The UI polls this file to show the user what's happening.

## Safety
*   **Payment**: NEVER submits payment without explicit user confirmation.
*   **Credentials**: Uses stored profiles if available; otherwise asks user to login manually.
