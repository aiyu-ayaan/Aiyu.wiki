# Global Search Feature

A powerful command palette-style search interface for quickly finding and navigating to any content across your portfolio website.

## 🔍 Overview

The Global Search feature provides instant access to all your content through a fast, keyboard-driven search interface. Inspired by modern code editors and applications, it allows users to quickly find pages, blogs, projects, and specific content without navigating through menus.

## 🎯 Key Features

- **Instant Search**: Real-time search across all content types
- **Keyboard-First**: Navigate entirely with keyboard shortcuts
- **Smart Results**: Searches blogs, projects, home, and about sections
- **Deep Linking**: Direct links to specific sections (e.g., About - Skills)
- **Debounced API**: Optimized search with 300ms debounce
- **Beautiful UI**: Animated modal with smooth transitions
- **Context Highlighting**: Different icons for different content types
- **Arrow Navigation**: Use keyboard arrows to select results
- **Fuzzy Matching**: Case-insensitive search across multiple fields

## ⌨️ Accessing Global Search

### Keyboard Shortcut
Press **`Ctrl + K`** (Windows/Linux) or **`Cmd + K`** (Mac) from anywhere on the site to open the search palette.

### Alternative Access
The search palette can also be triggered programmatically by dispatching a custom event:
```javascript
window.dispatchEvent(new Event('open-command-palette'));
```

### Closing the Search
- Press **`Esc`** to close
- Click outside the modal
- Select a result (automatically closes)

## 🔎 How to Use

### Basic Search Flow

1. **Open**: Press `Ctrl/Cmd + K`
2. **Type**: Start typing your search query
3. **Navigate**: Use `↑` and `↓` arrow keys to move through results
4. **Select**: Press `Enter` or click on a result
5. **Navigate**: Automatically redirected to the selected content

### Search Examples

```
Search Query         | Finds
---------------------|----------------------------------------
"react"              | Projects using React, blogs about React
"experience"         | About page - Experience section
"skills"             | About page - Skills section
"project name"       | Specific project by name
"blog title"         | Specific blog post
"typescript"         | Projects/blogs mentioning TypeScript
```

## 📊 Search Coverage

The global search indexes and searches through:

### 1. **Pages**
Static pages always available:
- Home (`/`)
- About (`/about-me`)
- Projects (`/projects`)
- Blogs (`/blogs`)
- Contact (`/contact-us`)
- GitHub (`/github`)

### 2. **Blog Posts**
Searches within (via PostgreSQL full-text search over a precomputed `tsvector` column):
- ✅ Blog titles
- ✅ Blog content
- ✅ Blog tags
- 📌 Only published blogs are searchable

Results link directly to the blog post page (`/blogs/<slug>`).

### 3. **Projects & Deployments**
Searches within (case-insensitive `ILIKE` matching):
- ✅ Project/deployment names
- ✅ Descriptions
- ✅ Technology stack
- ✅ Hosting provider / environment (deployments only)

Results link to `/projects/<slug>` or `/apps/<slug>`.

### 4. **Home Page Content**
Searches within:
- ✅ Your name
- ✅ Professional roles
- ✅ Code snippets displayed on home

Results link to homepage.

### 5. **About Page Sections**
Deep searches within:
- ✅ Professional summary
- ✅ Company names in experiences
- ✅ Job roles and titles
- ✅ Skills and technologies

**Smart Section Linking:**
- Summary match → `/about-me#summary`
- Experience match → `/about-me#experience`
- Skills match → `/about-me#skills`

## 🎨 User Interface

### Search Input
- **Placeholder**: "Search pages, blogs, projects..."
- **Live Feedback**: Shows "Searching..." indicator during API calls
- **Auto-focus**: Input is automatically focused when opened

### Results Display
Each result shows:
- **Icon**: Visual indicator of content type
  - 📄 Pages: Command icon
  - 📝 Blogs: Book icon
  - 💼 Projects: Briefcase icon
  - # General: Hash icon
- **Title**: Primary content title
- **Description**: Preview text (first 100 characters)
- **Hover Effect**: Highlights on mouse hover
- **Active State**: Blue highlight for selected item

### Keyboard Navigation
- `↓` Down Arrow: Move to next result
- `↑` Up Arrow: Move to previous result
- `Enter`: Select highlighted result
- `Esc`: Close search palette

### Visual States
- **Empty State**: "Start typing to search..."
- **No Results**: "No results found."
- **Loading**: Animated "Searching..." indicator
- **Results**: Scrollable list with smooth animations

## 🚀 Performance Optimizations

### Debouncing
- **300ms delay** before triggering API search
- Prevents excessive API calls while typing
- Cancels previous requests on new input

### Result Limiting
Search returns most relevant results sorted by date (newest first).

### Lazy Loading
Home and About models are imported dynamically to reduce initial bundle size.

### Efficient Queries
- Blogs use PostgreSQL full-text search (`websearch_to_tsquery` against a GIN-indexed `tsvector` column), ranked with `ts_rank`
- Projects/Deployments use `ILIKE` pattern matching with escaped wildcards
- Selects only the columns each result needs via raw `SELECT`
- Parallel queries with `Promise.all()`
- Results are cached briefly (`CACHE_TTL.SHORT`, ~30s) in the app's in-memory cache, keyed by the lowercased query

## 🔧 Technical Implementation

### Frontend Component
**File**: `src/app/components/shared/CommandPalette.js`

**Technologies:**
- React hooks (useState, useEffect, useMemo, useRef)
- Next.js router for navigation
- Framer Motion for animations
- Lucide React for icons

**Key Features:**
- Debounced search with useRef timeout
- Combined local and remote results
- Keyboard event handling
- Body scroll lock when open

### Backend API
**Endpoint**: `/api/global-search?q=[query]`

**File**: `src/app/api/global-search/route.js`

**Process:**
1. Receives search query via URL parameter (`?q=`)
2. Checks the in-memory cache first (`db:search:<query>`)
3. On a cache miss, runs Prisma `$queryRaw` full-text/`ILIKE` queries against Postgres in parallel, plus in-JS regex matching over the already-fetched Home/About singletons
4. Formats results with type, title, description, path, date
5. Sorts by date (newest first)
6. Returns JSON response

**Searched Models:**
- Blogs (`Blog`) — full-text search, published only
- Projects (`Project`) — `ILIKE`
- Deployments (`Deployment`) — `ILIKE`
- Home (`Home`) — singleton, matched in JS
- About (`About`) — singleton, matched in JS

## 📝 API Response Format

```json
{
  "results": [
    {
      "type": "blog",
      "title": "Getting Started with React",
      "description": "Learn the basics of React...",
      "path": "/blogs/getting-started-with-react",
      "date": "2024-01-15T00:00:00.000Z"
    },
    {
      "type": "project",
      "title": "Portfolio Website",
      "description": "A modern portfolio built with...",
      "path": "/projects/portfolio-website",
      "date": "2024"
    },
    {
      "type": "page",
      "title": "About - Skills",
      "description": "Technical skills and proficiencies.",
      "path": "/about-me#skills",
      "date": "2024-12-30T00:00:00.000Z"
    }
  ]
}
```

## 🎯 Content Type Icons

| Type | Icon | Color |
|------|------|-------|
| Page | `<Command />` | Gray |
| Blog | `<BookOpen />` | Gray |
| Project | `<Briefcase />` | Gray |
| General | `<Hash />` | Gray |
| Active | Any Icon | Blue |

## 💡 Tips & Tricks

### Efficient Searching
1. **Be specific**: More specific queries yield better results
2. **Try variations**: Search for "React" or "React.js"
3. **Use keywords**: Search technology names, job titles, company names
4. **Partial matches**: Works with incomplete words

### Keyboard Power User
1. Open search with `Ctrl/Cmd + K`
2. Type query
3. Use arrow keys to navigate
4. Press Enter to select
5. Never touch the mouse! 🖱️❌

### Finding Specific Content
- **Find a blog**: Type unique words from the title
- **Find skills**: Search skill name to jump to skills section
- **Find project**: Search project name or technology
- **Find experience**: Search company name or job title

## 🔐 Privacy & Security

### Data Exposure
- Only **published** blogs are searchable
- All projects are searchable (ensure sensitive data isn't in descriptions)
- Home and About content is searchable (public by design)

### Query Sanitization
- Raw SQL is sent via Prisma's `$queryRaw` tagged template, which parameterizes `${query}` — no string concatenation, no injection risk
- `ILIKE` wildcard characters (`%`, `_`, `\`) in the user's query are escaped before building the pattern
- Query parameters are URL-encoded

### Rate Limiting
Consider implementing rate limiting on the API endpoint for production:
```javascript
// Example: 10 requests per minute per IP
```

## 🐛 Common Issues

### Search Not Working
**Symptoms**: No results appear
**Solutions:**
- Check the Postgres connection (`npm run docker:logs`)
- Verify database has content
- Check browser console for errors
- Ensure blogs are published

### Keyboard Shortcut Conflicts
**Symptoms**: `Ctrl/Cmd + K` doesn't work
**Solutions:**
- Check for browser extension conflicts
- Try in incognito mode
- Verify no other app is capturing the shortcut

### Slow Search Performance
**Symptoms**: Long delay between typing and results
**Solutions:**
- Confirm the GIN index on `Blog."searchVector"` exists (created by the Prisma migration)
- Reduce debounce delay (adjust with caution)
- Limit result count in API (`SEARCH_LIMITS` in `route.js`)

### Results Not Clickable
**Symptoms**: Clicking results doesn't navigate
**Solutions:**
- Check browser console for navigation errors
- Verify paths are correct in database
- Check router implementation

## 🚀 Future Enhancements

Potential features for future releases:
- **Search Filters**: Filter by type (blogs only, projects only)
- **Search History**: Show recent searches
- **Keyboard Shortcuts**: Show available shortcuts in footer
- **Tags Search**: Dedicated tag-based filtering
- **Highlighted Matches**: Highlight search terms in results
- **Search Analytics**: Track popular searches
- **Voice Search**: Voice-activated search
- **Recent Items**: Show recently viewed content
- **Bookmarks**: Favorite/pin important pages
- **Search Suggestions**: Auto-complete search terms

## 🔗 Integration with Other Features

### Works With Terminal Navigation
- **Global Search**: `Ctrl/Cmd + K` - Search all content
- **Terminal**: `Ctrl/Cmd + \`` - Command-line navigation
- Two complementary ways to navigate the site

**When to Use Each:**
- **Global Search** → Finding content by keywords, searching within content
- **Terminal** → Quick page navigation, Unix-like commands, fun commands

### Navigation Comparison
| Feature | Shortcut | Strength | Use Case |
|---------|----------|----------|----------|
| Global Search | `Ctrl/Cmd + K` | Content search | "Find blog about React hooks" |
| Terminal | `Ctrl/Cmd + \`` | Path navigation | "cd blogs/My Blog Title" |

### Works With Navigation
- Search results respect authentication
- Admin pages accessible if logged in
- External links open in new tabs

## 📚 Related Documentation

- [Terminal Feature](./Terminal-Feature.md) - Command-line navigation
- [Admin Panel Guide](./Admin-Panel.md) - Content management
- [API Documentation](./API-Documentation.md) - All API endpoints

## 🛠️ Customization

### Changing Keyboard Shortcut
Edit `CommandPalette.js`:
```javascript
const SHORTCUT_KEY = "k"; // Change to any key
```

### Adjusting Debounce Delay
Edit the timeout in `CommandPalette.js`:
```javascript
searchTimeout.current = setTimeout(async () => {
  // Search logic
}, 300); // Change 300ms to desired delay
```

### Adding More Searchable Fields
Edit the raw query in `src/app/api/global-search/route.js`:
```javascript
prisma.$queryRaw`
    SELECT id, name, slug, description, year
    FROM "Project"
    WHERE name ILIKE ${pattern}
       OR description ILIKE ${pattern}
       OR array_to_string("techStack", ' ') ILIKE ${pattern}
       OR category ILIKE ${pattern} -- Add new field
    ORDER BY "displayOrder" ASC, year DESC
    LIMIT ${SEARCH_LIMITS.PROJECTS}
`
```

### Styling Customization
The component uses Tailwind CSS classes. Key areas:
- Modal backdrop: `.backdrop-blur-sm .bg-black/40`
- Input area: `.bg-transparent .text-gray-200`
- Result items: `.hover:bg-gray-800/50`
- Active state: `.bg-blue-600/10 .text-blue-400`

## 📊 PostgreSQL Indexes

The `Blog` model maintains a generated `tsvector` column (`searchVector`)
with a GIN index for fast full-text search, defined in
`prisma/schema.prisma` and created via migration — no manual indexing step
needed for blogs. Project/Deployment search uses `ILIKE`, which doesn't
benefit from a standard B-tree index; if you need it to scale to a very
large catalog, consider adding a `pg_trgm` GIN index on the searched
columns.

## 🎓 Learning Resources

### Understanding the Code
- **Debouncing**: [JavaScript Debouncing Explained](https://www.freecodecamp.org/news/javascript-debounce-example/)
- **Framer Motion**: [Animation Library Docs](https://www.framer.com/motion/)
- **Postgres Full-Text Search**: [PostgreSQL Text Search Documentation](https://www.postgresql.org/docs/current/textsearch.html)

---

**Note**: The Global Search feature provides a modern, efficient way to navigate content. It's particularly useful for portfolios with extensive content (many blogs, projects, etc.). Regular content updates automatically reflect in search results without any configuration needed.
