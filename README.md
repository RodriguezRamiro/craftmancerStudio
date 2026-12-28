# Craftmancer Studios

**Natural Light Atelier — Ars Magna & Chiaroscuro**

Craftmancer Studios is a digital art gallery presenting symbolic oil paintings through a curated exhibition experience. Built around the principles of natural light, chiaroscuro, symbolism, and classical artistic influence, the website provides an online space for presenting artwork and documenting the artist's practice.

The platform combines a public-facing gallery with a private Artist Admin dashboard for managing artwork and exhibitions.

**Live Website:** [https://craftmancerstudio.vercel.app]

---

## Project Overview

Craftmancer Studios is organized around two primary interfaces:

### Public Gallery

The public website presents the artistic work through a curated digital exhibition experience.

Its functionality includes:

- Dynamic artwork retrieval from Supabase.
- Exhibition-based artwork organization.
- Featured artwork presentation.
- Artwork metadata and descriptions.
- Individual artwork viewing.
- Light and dark theme support.
- Responsive layouts.

### Artist Administration

The private administration dashboard provides the tools necessary to maintain the gallery.

Its functionality includes:

- Administrator authentication.
- Artwork creation and editing.
- Artwork image uploads and replacement.
- Artwork publishing and unpublishing.
- Artwork deletion.
- Exhibition creation and editing.
- Artwork-to-exhibition assignment.
- Exhibition deletion.
- Automatic catalog numbering.
- Artwork display ordering.

---

## Technology Stack

| Technology | Purpose |
|---|---|
| HTML5 | Page structure |
| CSS3 | Styling and responsive layouts |
| JavaScript | Frontend functionality |
| Supabase JS v2 | Backend communication |
| Supabase PostgreSQL | Database |
| Supabase Storage | Artwork image storage |
| Supabase Auth | Administrator authentication |
| Row Level Security | Database access control |
| GitHub | Source control |
| Vercel | Hosting and deployment |

The frontend uses vanilla JavaScript without a frontend framework.

---

## Project Structure

```text
craftmancerStudio/
│
├── admin.html
├── admin.js
├── adminLogin.css
│
├── adminDashboard.html
├── adminDashboard.js
├── adminDashboard.css
│
├── exhibitions.html
├── exhibitions.js
├── exhibitions.css
│
├── index.html
├── script.js
├── style.css
│
├── resetPassword.html
├── resetPassword.js
│
├── theme.js
├── supabaseTest.js
│
├── assets/
│   └── images/
│
├── README.md
└── technicalNotes.txt
```

### File Responsibilities

**Public Gallery**
- `index.html` — Main gallery page.
- `style.css` — Main gallery styling.
- `script.js` — Public artwork retrieval and gallery behavior.

**Exhibitions**
- `exhibitions.html` — Exhibition archive.
- `exhibitions.css` — Exhibition-specific styling.
- `exhibitions.js` — Exhibition retrieval and presentation.

**Artist Administration**
- `admin.html` — Administrator login.
- `adminLogin.css` — Login page styling.
- `admin.js` — Authentication and password recovery initiation.
- `adminDashboard.html` — Private administration interface.
- `adminDashboard.css` — Dashboard styling.
- `adminDashboard.js` — Artwork and exhibition management.

**Shared Functionality**
- `theme.js` — Shared light and dark theme behavior.
- `resetPassword.html` and `resetPassword.js` — Password recovery interface.
- `supabaseTest.js` — Supabase client initialization and connection support.

---

## Backend Architecture

Supabase provides the backend infrastructure.

### Database

The application primarily uses two PostgreSQL tables:

**artworks**

Stores individual artwork records, including their metadata, image URLs, exhibition assignments, publication status, and display ordering.

**exhibitions**

Stores exhibition records used to organize and present related artworks.

### Storage

Artwork images are uploaded to the Supabase Storage bucket and referenced through their stored image URLs.

### Authentication and Security

Supabase Authentication protects the private Artist Admin interface.

Row Level Security policies restrict public access to published content while allowing authenticated administrative operations according to the configured database policies.

Authentication redirect configuration supports both the current and previous production domains.

---

## Development and Deployment

The project is maintained through GitHub and deployed using Vercel.

### Project Identification

Component:                          Configuration
Local project directory  | craftmancerStudio
GitHub repository        | RodriguezRamiro/craftmancerStudio
Production branch        | main
Vercel project           | craftmancerstudio
Production URL           | https://craftmancerstudio.vercel.app

### Local Development

1. Clone the repository.
2. Open the project directory.
3. Configure the Supabase connection using the project's existing client initialization.
4. Run the website through a local development server.
5. Test the public gallery and administrative interfaces.

### Deployment

Changes are committed and pushed to the GitHub repository.

Vercel handles deployment from the connected repository.

Typical Git workflow:

```bash
git add .
git commit -m "Describe your changes"
git push origin main
```

---

### Previous Production Address

The previous Vercel production address remains configured:

https://gallery-template-three.vercel.app

It remains assigned to the same Vercel project alongside the new production address.

## Development Status

**Initial Development Phase: Complete**

The public gallery and private Artist Admin dashboard are published and operational.

The current implementation supports the complete artwork and exhibition management workflow.

Future development may introduce additional functionality or refinements as the artistic archive grows.

For a detailed development history and implementation record, see `technicalNotes.txt`.

---

## Design Philosophy

Craftmancer Studios follows a restrained visual language inspired by classical painting, natural illumination, and the relationship between light and shadow.

The interface is designed to complement the artwork rather than compete with it.

**Natural Light Atelier**

*Light. Shadow. Meaning.*

*Created with intention.*