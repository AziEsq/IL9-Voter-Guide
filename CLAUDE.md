# CLAUDE.md - AI Assistant Guide for IL-9 Voter Guide

This document provides comprehensive guidance for AI assistants working with this codebase.

## Project Overview

**IL-9 Voter Guide 2026** is an interactive voter comparison tool for the Illinois 9th Congressional District Democratic Primary. It allows users to compare candidates' positions on various policy topics with filtering, search, and multiple view modes.

**Live Data Source**: Airtable API (candidates and position statements are fetched in real-time)

## Directory Structure

```
IL9-Voter-Guide/
├── index.html           # HTML entry point with Google Fonts import
├── package.json         # Dependencies and npm scripts
├── vite.config.js       # Vite build configuration (port 3000)
├── README.md            # User-facing documentation
├── DEPLOYMENT_GUIDE.md  # Deployment instructions
├── CLAUDE.md            # This file (AI assistant guide)
└── src/
    ├── main.jsx         # React app bootstrap
    ├── VoterGuide.jsx   # Main application component (~900 lines)
    ├── config.js        # Airtable API configuration
    └── index.css        # Custom Tailwind-like utility classes
```

## Technology Stack

| Technology | Version | Purpose |
|------------|---------|---------|
| React | 18.2.0 | UI framework |
| Vite | 4.3.9 | Build tool & dev server |
| Lucide React | 0.263.1 | Icons (Check, ExternalLink, Filter, X, RefreshCw, Search) |
| Airtable REST API | v0 | Backend data source |

**No Tailwind CSS** - Uses hand-crafted utility classes in `src/index.css`

## Key Files

### `src/VoterGuide.jsx`
The main application component containing all business logic. This is a monolithic component using React hooks:

**State Variables:**
- `candidates` - Array of candidate objects from Airtable
- `statements` - Array of position statements from Airtable
- `loading` / `error` - Loading and error states
- `selectedCandidates` - Array of candidate IDs for filtering
- `selectedTopics` - Array of topic names for filtering
- `viewMode` - 'cards' or 'table'
- `showFilters` - Mobile filter panel visibility
- `searchQuery` - Full-text search string

**Key Functions:**
- `fetchData()` - Fetches candidates and statements from Airtable API (lines 95-200)
- `toggleCandidate(id)` / `toggleTopic(topic)` - Filter toggle handlers
- `getStatementsForCandidate(candidateId, topic)` - Gets filtered statements

**Sub-components:**
- `Tooltip` - Reusable tooltip component (lines 6-60)

### `src/config.js`
Airtable configuration with:
- `baseId` - Airtable base identifier
- `personalAccessToken` - API authentication token
- `candidatesTableName` - 'Candidates'
- `statementsTableName` - 'Position Statements'

### `src/index.css`
Custom Tailwind-like utility classes. Does NOT use actual Tailwind CSS - these are hand-written CSS classes that mimic Tailwind naming conventions.

**Key class patterns:**
- Spacing: `p-4`, `px-6`, `mb-4`, `gap-2`
- Typography: `text-sm`, `font-bold`, `text-center`
- Layout: `flex`, `grid`, `items-center`, `justify-between`
- Responsive: `lg:grid-cols-12`, `lg:hidden`, `sm:flex-row`
- Custom scrollbar styling for filter lists and table

## Data Models

### Candidate Object
```javascript
{
  id: string,           // Airtable record ID
  firstName: string,
  lastName: string,
  party: string,
  website: string,
  email: string,
  facebook: string,
  twitter: string,
  instagram: string,
  photoUrl: string | null  // From Airtable Photo attachment
}
```

### Position Statement Object
```javascript
{
  key: string,          // StatementID or StatementKey
  candidateId: string,  // Links to candidate.id (Airtable record ID)
  topic: string,        // Topic name (e.g., "Healthcare", "Education")
  statement: string,    // Formatted position statement
  rawStatement: string, // Original source text
  label: string,        // Position label (e.g., "Support", "Oppose")
  sourceURL: string,    // Link to source
  sourceType: string    // Source type (e.g., "Website", "Campaign")
}
```

### Airtable Field Mapping
The code handles multiple field naming conventions from Airtable:

| App Field | Airtable Fields (fallbacks) |
|-----------|----------------------------|
| `key` | StatementID, StatementKey, record.id |
| `candidateId` | CandidateKey (array - takes first element) |
| `topic` | TopicName (array), Topic |
| `rawStatement` | 'Raw Statement', RawStatement |
| `sourceURL` | SourceURL, sourceURL |

## Development Commands

```bash
# Install dependencies
npm install

# Run development server (port 3000)
npm run dev

# Build for production
npm run build

# Preview production build
npm run preview
```

## Code Conventions

### Styling Approach
1. **Inline styles** for dynamic values (colors, gradients, positioning)
2. **CSS utility classes** for layout, typography, spacing
3. **CSS variables** for scrollbar styling (`scrollbarWidth`, `scrollbarColor`)

### Color Palette
| Color | Hex | Usage |
|-------|-----|-------|
| Primary Blue | `#1e40af`, `#3b82f6` | Headers, buttons, links |
| Success Green | `#10b981`, `#059669` | Refresh button, topic tags |
| Error Red | `#dc2626`, `#ef4444` | Clear buttons, error states |
| Neutral Slate | `#64748b`, `#94a3b8` | Muted text, borders |
| Background | `#f8f9fa`, `#e9ecef` | Page background gradient |

### Component Patterns

**Conditional Rendering:**
```jsx
{viewMode === 'cards' && (
  // Cards view JSX
)}
{viewMode === 'table' && (
  // Table view JSX
)}
```

**Filter Logic (useMemo):**
```jsx
const filteredStatements = useMemo(() => {
  return statements.filter(stmt => {
    const candidateMatch = selectedCandidates.length === 0 || selectedCandidates.includes(stmt.candidateId);
    const topicMatch = selectedTopics.length === 0 || selectedTopics.includes(stmt.topic);
    const searchMatch = searchQuery.trim() === '' ||
      stmt.statement.toLowerCase().includes(searchQuery.toLowerCase());
    return candidateMatch && topicMatch && searchMatch;
  });
}, [statements, selectedCandidates, selectedTopics, searchQuery]);
```

## Common Tasks

### Adding a New Filter Type
1. Add state variable: `const [selectedX, setSelectedX] = useState([]);`
2. Add toggle function: `const toggleX = (value) => { ... }`
3. Add to `filteredStatements` useMemo logic
4. Add UI checkbox group in the filter sidebar
5. Add to Active Filters summary section

### Adding a New Candidate Field
1. Update field extraction in `fetchData()` (around line 117-131)
2. Add to candidate object structure
3. Update display in both Cards and Table views

### Adding a New View Mode
1. Add to `viewMode` state (currently 'cards' | 'table')
2. Add button to View Toggle section
3. Add conditional rendering block for new view

### Modifying Table View Columns
Table headers are dynamically generated from `filteredTopics`. To add static columns:
1. Add `<th>` element in thead
2. Add corresponding `<td>` element in tbody row mapping

## Important Caveats

### Airtable API
- **Pagination**: Position statements fetch uses pagination (100 records per page)
- **Link fields**: CandidateKey and TopicName are link fields that return arrays
- **Rate limits**: Airtable has rate limits; avoid rapid repeated refreshes
- **Token security**: The personal access token is committed to the repo (not ideal for production)

### CSS Utility Classes
- These are NOT Tailwind CSS - modifying tailwind.config.js won't work
- To add new utilities, edit `src/index.css` directly
- Responsive prefixes (`lg:`, `md:`, `sm:`) are manually implemented

### Browser Compatibility
- Custom scrollbar styles use `::-webkit-scrollbar` (WebKit browsers only)
- Firefox uses `scrollbar-width` and `scrollbar-color` properties
- Synchronized horizontal scrolling uses refs and event handlers

### State Management
- All state is local to VoterGuide component
- No global state management (Redux, Context, etc.)
- Data is refetched on manual refresh; no automatic polling

## Deployment

**Primary deployment**: Vercel (auto-deploys from GitHub)

1. Push changes to GitHub
2. Vercel auto-deploys within 30-60 seconds
3. No environment variables needed (token is in code)

**Manual build:**
```bash
npm run build
# Output: dist/ folder
```

## Testing

No automated tests are currently implemented. Manual testing checklist:
- [ ] Data loads correctly
- [ ] Candidate filtering works
- [ ] Topic filtering works
- [ ] Search filtering works
- [ ] Cards view displays correctly
- [ ] Table view displays correctly with horizontal scroll
- [ ] Mobile responsive layout works
- [ ] Filter toggle on mobile works
- [ ] External links open in new tabs
- [ ] Refresh button reloads data

## File Size Reference

| File | Lines | Purpose |
|------|-------|---------|
| VoterGuide.jsx | ~893 | Main app component |
| index.css | ~249 | Utility CSS classes |
| config.js | ~7 | Airtable configuration |
| main.jsx | ~10 | App bootstrap |

## Quick Reference

### Adding Debug Logging
The codebase uses `console.log` for debugging Airtable responses:
```javascript
console.log('Raw statements from Airtable:', allStatements.length, 'records');
console.log('First statement fields:', allStatements[0].fields);
```

### API Endpoint Pattern
```
GET https://api.airtable.com/v0/{baseId}/{tableName}
Authorization: Bearer {personalAccessToken}
```

### Font Stack
```css
font-family: 'IBM Plex Sans', system-ui, sans-serif;
```
IBM Plex Sans is loaded from Google Fonts in `index.html`.
