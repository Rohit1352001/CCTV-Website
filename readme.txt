
PROJECT EXPLAINATION:


This project is a web-based Command and Control system made for monitoring and managing a smart building. 
It helps operators watch live camera feeds, check alerts, and handle incidents in one place.
The Main Dashboard shows multiple camera views from different areas of the building. On the side, 
there is an alert panel that shows security alerts like Intrusion, Loitering, Tampering,
and sensor-based alerts like Temperature Breach, Smoke Detection, or Door Force Open. 
Alerts can be filtered by type, severity, or building zone so the operator can find important issues quickly. 
There is also a timeline to review past incidents.

The Incident Details Page shows full information about any alert. It includes the incident ID, time, 
location, camera snapshot, related sensors, and notes where the operator can write what actions were taken. 
This makes it easy to keep proper records for future reference.

We created this project using HTML, CSS, and JavaScript.
HTML was used to build the structure of the pages.
CSS was used for styling, making the dashboard clean, modern, and responsive.
JavaScript was used to make the dashboard interactive, like filtering alerts, switching between pages, 
and showing live data updates.

This project shows how coding can be used to create a real, working security dashboard for smart buildings, combining design, functionality, and real-time monitoring.


Files:
1. index.html - Main Dashboard View
   - Displays live camera feed tiles.
   - Shows an alert summary panel.
   - Includes filters to sort alerts by type, severity, and zone.
   - Contains a time slider for browsing incidents over a time range.

2. incident.html - Incident Detail View
   - Displays detailed information about a selected incident.
   - Shows incident metadata (type, location, timestamp, severity).
   - Displays a snapshot from the related video feed.
   - Lists linked sensor inputs.
   - Provides a resolution notes section for operators.

Technologies Used:
- HTML5 for page structure.
- CSS3 for styling and responsive layout.
- JavaScript for interactive elements like filtering and time slider functionality.

Development Steps:
1. Designed the layout structure in HTML with semantic tags.
2. Styled components with CSS for a clean and modern dashboard look.
3. Added JavaScript logic for filter dropdowns and interactive time slider.
4. Linked both pages so clicking an incident on the dashboard navigates to its details page.
5. Ensured responsive design so the interface works on both desktop and tablet screens.
