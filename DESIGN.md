# Lilt interface

Lilt is a desktop notebook for meetings. The Meeting desk shows recent notes and the next calendar event. The sidebar head holds search, New note, and Ask Lilt. Keep those actions available throughout the workspace.

## Navigation and editing

- Use one sidebar for views, spaces, and folders. Opening a note gives the editor the main area. Its back button returns to the view that opened it.
- Search from the sidebar covers all notes. Keep transcript search inside the current note.
- Keep Notes, Summary, and Transcript easy to switch between. When Lilt creates a summary, open it.
- Use an explicit recording action. It lives in the recording dock floating at the bottom of the note: a light pill when idle, a graphite pill with timer, levels, pause and stop while live. The sidebar shows the recording state and a way back to it while the user browses other views.

## Styling and copy

- Use the shared light and dark tokens in `src/index.css`. The app sits on a stone canvas; the page and chat are inset near-white sheets. Graphite type, fine dividers, and one ink-blue accent for actions and selection.
- Reserve coral (`--rec`) for recording. Nothing else uses it.
- Use one sans-serif family throughout. Hierarchy comes from weight and tight tracking on titles, not a second typeface. Reserve monospace for counters, dates, and timestamps.
- Use rows for collections. Use borders to group controls and shadows for floating UI.
- Give empty states a next action where one exists. Label controls with the action they take, especially when an action starts recording or opens a call.
- Preserve visible keyboard focus. Use native modal dialogs and keep recording and navigation controls reachable by keyboard.
