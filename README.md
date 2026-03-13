# Academic Tools - Citations, References & Data Visualization

A comprehensive academic toolkit built with Next.js 16 and Supabase for generating citations, managing references, and creating interactive data visualizations.

## Features

### 🎯 Citation Generator
- **Multiple Formats**: Generate citations in APA, MLA, and Chicago styles
- **Complete Metadata**: Support for titles, authors, publication, URL, DOI, and more
- **One-Click Copy**: Easily copy formatted citations to clipboard
- **Save & Manage**: Store citations in your personal database for future use

### 📚 References Manager
- **Comprehensive Database**: Create and organize your academic sources
- **Source Types**: Support for books, journal articles, websites, theses, and more
- **Search & Filter**: Quickly find references by title or author
- **Rich Metadata**: Store publication details, URLs, DOIs, and personal notes
- **Cloud Storage**: All references backed up in Supabase

### 📊 Data Visualization
- **Multiple Chart Types**: Create line, bar, pie, and area charts
- **Interactive Charts**: Hover tooltips, legends, and zoom capabilities
- **Custom Data Points**: Add unlimited data points to your charts
- **Beautiful Design**: Professional visualizations ready for presentations
- **Easy Customization**: Modify chart titles and axis labels

## Tech Stack

- **Framework**: Next.js 16 (App Router)
- **UI Library**: React 19 with shadcn/ui components
- **Database**: Supabase (PostgreSQL with Row Level Security)
- **Charts**: Recharts for interactive visualizations
- **Authentication**: Supabase Auth with email/password
- **Styling**: Tailwind CSS v4
- **Icons**: Lucide React

## Getting Started

### 1. Install Dependencies
```bash
npm install
# or
pnpm install
```

### 2. Set Up Supabase
Make sure your Supabase integration is configured in the v0 UI (Settings > Vars).

The following environment variables are required:
- `NEXT_PUBLIC_SUPABASE_URL`
- `NEXT_PUBLIC_SUPABASE_ANON_KEY`

### 3. Create Database Tables
The database schema includes three main tables:
- `citations` - Store formatted citations with metadata
- `references` - Manage your research sources
- `visualizations` - Save your charts and data

Run the migration script to set up the database:
```bash
# This will be executed automatically if not already done
psql -d your_database < scripts/001_create_tables.sql
```

### 4. Run the Development Server
```bash
npm run dev
# or
pnpm dev
```

Open [http://localhost:3000](http://localhost:3000) to view the application.

## Project Structure

```
app/
├── page.tsx                    # Home page with feature overview
├── citations/
│   └── page.tsx               # Citation generator tool
├── references/
│   └── page.tsx               # References manager
├── visualizations/
│   └── page.tsx               # Data visualization tool
├── api/
│   ├── citations/             # Citation CRUD endpoints
│   ├── references/            # References CRUD endpoints
│   └── visualizations/        # Visualization CRUD endpoints
├── auth/
│   ├── login/                 # Login page
│   ├── sign-up/               # Sign-up page
│   ├── sign-up-success/       # Sign-up confirmation
│   └── error/                 # Auth error handling
├── protected/                 # Protected route (redirect)
└── layout.tsx                 # Root layout with metadata

lib/
├── supabase/
│   ├── client.ts              # Browser client
│   ├── server.ts              # Server client
│   └── proxy.ts               # Session management
├── citation-formatter.ts      # Citation formatting logic

scripts/
└── 001_create_tables.sql      # Database schema

middleware.ts                  # Request handling and auth
```

## Key Features Explained

### Citation Formatting
The citation formatter supports three academic standards:
- **APA**: "Author & Author (Year). Title. Publication."
- **MLA**: "Author and Author. "Title." Publication, Year."
- **Chicago**: "Author, Publication (Year). "Title.""

All formatting rules are defined in `lib/citation-formatter.ts`.

### Database Security
All data is protected with Row Level Security (RLS) policies:
- Users can only view/edit their own citations, references, and visualizations
- Automatic user_id assignment on creation
- Secure deletion with user verification

### API Endpoints
All API endpoints are protected and require authentication:
- `GET /api/citations` - Fetch user's citations
- `POST /api/citations` - Create new citation
- `GET /api/references` - Fetch user's references
- `POST /api/references` - Create new reference
- `DELETE /api/references/[id]` - Delete reference
- `GET /api/visualizations` - Fetch user's visualizations
- `POST /api/visualizations` - Create new visualization
- `DELETE /api/visualizations/[id]` - Delete visualization

## Authentication Flow

1. **Sign Up**: Users create an account with email and password
2. **Email Confirmation**: Users confirm their email address
3. **Login**: After confirmation, users log in
4. **Protected Routes**: All tools require authentication
5. **Session Management**: Secure session cookies via middleware

## Styling & Customization

The app uses Tailwind CSS v4 with a professional color scheme:
- **Primary**: Blue (#3b82f6)
- **Success**: Emerald (#10b981)
- **Warning**: Amber (#f59e0b)
- **Danger**: Red (#ef4444)
- **Accent**: Purple (#8b5cf6)

Customize colors in `app/globals.css` under the design tokens section.

## Performance Optimizations

- **Server-Side Rendering**: Pages render on the server when possible
- **Client Components**: Used selectively for interactive features
- **Caching**: RLS policies ensure efficient database queries
- **Responsive Design**: Mobile-first approach with Tailwind breakpoints

## Troubleshooting

### Authentication Issues
- Ensure Supabase integration is properly configured
- Check that email confirmation is enabled in Supabase
- Verify environment variables are set correctly

### Database Errors
- Check that database tables exist (run migration script)
- Ensure RLS policies are properly configured
- Verify user is authenticated before CRUD operations

### Chart Display Issues
- Ensure data points have valid names and numeric values
- Check browser console for Recharts errors
- Verify chart type matches data structure

## Future Enhancements

- [ ] Export citations to BibTeX/RIS formats
- [ ] Batch import references from BibTeX
- [ ] Collaborative research projects
- [ ] Citation statistics and analytics
- [ ] Advanced data analysis tools
- [ ] Custom chart types and themes
- [ ] PDF export for visualizations

## Support

For issues or questions, please check:
1. The [Supabase documentation](https://supabase.com/docs)
2. The [Next.js documentation](https://nextjs.org/docs)
3. The [Recharts documentation](https://recharts.org)

## License

This project is open source and available under the MIT License.
