# ERP-Delivery-Review-Dashboard
This is a single-file project governance dashboard for weekly internal delivery reviews:
milestones, open decisions (Azure DevOps) and resource constraints across ERP implementations.

## Run
Open `index.html` in a browser. No build step, no dependencies (IBM Plex loads from Google Fonts, with fallbacks).

## Data
- Stored in the browser's localStorage (per person, per browser). Use **Edit data** to paste project JSON.
- **Import decisions** reads an Azure DevOps "Export to CSV": ID, Title, State, Assigned To, Created Date,
  Due Date/Target Date, Priority, Tags. Tag `blocks:<milestone id or name>` links a decision to a milestone.
- Status thresholds live in the `T` object at the top of the script.

## Deploy
Any static host works: Azure Static Web Apps, GitHub Pages, SharePoint, IIS/nginx.
