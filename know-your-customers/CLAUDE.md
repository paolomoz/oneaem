# Know Your Customers PWA

## Project Overview
A 60-minute prototype Progressive Web App for visualizing customer content usage metrics. Built as a mobile-first single HTML file with embedded CSS/JavaScript.

## Architecture Constraints
- **Single HTML file**: All CSS and JavaScript embedded in `implementation/index.html`
- **No build tools**: Pure HTML/CSS/JavaScript, no npm or bundlers
- **External dependency**: Chart.js 4.4.1 via CDN only

## Design Requirements
- **Mobile-first**: Responsive design starting at 375px width
- **Touch targets**: Minimum 44x44px for all interactive elements
- **Layouts**: Flexbox-based responsive grids
- **Breakpoints**:
  - Default: Single column
  - 600px+: 2-column card grid
  - 900px+: 3-column card grid with max-width container

## Data Model Schema
```javascript
{
  customerId: string,      // e.g., "CUST-001"
  customerName: string,    // e.g., "Acme Corporation"
  industry: string,        // e.g., "Retail", "Healthcare", "Finance"
  totalPages: number,      // Content pages count
  totalAssets: number,     // Digital assets count
  contentFragments: number,// Content fragments count
  lastUpdated: string      // ISO 8601 timestamp
}
```

## Key Features
1. **Customer List View**: Searchable grid of customer cards
2. **Customer Detail View**: Metrics cards + Chart.js visualizations (bar/pie/doughnut)
3. **Comparison View**: Aggregate stats + industry breakdown charts

## File Structure
```
know-your-customers/
├── CLAUDE.md              # This file
└── implementation/
    └── index.html         # Complete PWA
```
