# NotesGO

A fast, clean, and modern note-taking web application built with Next.js, TypeScript, Tailwind CSS, and Supabase.

## Features

- **Create & Organize Notes:** Quickly jot down, edit, and manage your thoughts in a distraction-free interface.
- **Cloud Sync & Storage:** Powered by Supabase for reliable real-time database storage and authentication.
- **Responsive Design:** Styled with Tailwind CSS for seamless use across desktop and mobile devices.
- **Type-Safe Codebase:** Built end-to-end with TypeScript and Next.js.

## Tech Stack

- **Framework:** Next.js (App Router)
- **Language:** TypeScript
- **Styling:** Tailwind CSS & PostCSS
- **Backend & Database:** Supabase

## Getting Started

### Prerequisites

- Node.js (v18 or higher)
- npm, yarn, or pnpm
- A Supabase project

### Installation

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/codewithsumanbyte/NotesGO.git](https://github.com/codewithsumanbyte/NotesGO.git)
   cd NotesGO
   ```

2. **Install dependencies:**
   ```bash
   npm install
   ```

3. **Configure environment variables:**
   Create a `.env.local` file in the root directory and add your Supabase credentials:
   ```env
   NEXT_PUBLIC_SUPABASE_URL=your_supabase_project_url
   NEXT_PUBLIC_SUPABASE_ANON_KEY=your_supabase_anon_key
   ```

4. **Run the development server:**
   ```bash
   npm run dev
   ```
   Open [http://localhost:3000](http://localhost:3000) in your browser to view the application.

## Project Structure

```text
NotesGO/
├── public/            # Static assets
├── scripts/           # Utility and setup scripts
├── src/               # Application source code (components, pages/app, lib)
├── supabase/          # Supabase configuration and migrations
├── next.config.mjs    # Next.js configuration
├── tailwind.config.ts # Tailwind CSS configuration
└── package.json       # Project dependencies and scripts
```

## License

This project is open source and available under the MIT License.
