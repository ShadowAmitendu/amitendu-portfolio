---
layout: base.njk
draft: false
featured: true
title: PlacementResume
headerTagline: A Word-inspired resume editor, built for precision.
description: A client-side A4 resume builder designed for placement preparation.
  It features drag-and-drop section management, Computer Modern typography,
  multi-page print layouts, and lossless PDF import, allowing users to create
  and customise resumes directly in their browser without a backend.
date: 2026-04-19
order: 2
projectType: web
platforms:
  - Web
  - Windows
  - Android
projectStatus: maintained
role: Frontend Developer and Design System!
context: Personal and Professional
duration: 7 Months
stack:
  - React 19
  - TypeScript
  - Vite
  - Fluent UI React Components & Icons
highlights:
  - WYSIWYG editing
  - A4 pagination
  - 20+ fonts
  - 11 themes
links:
  - label: Github
    url: https://github.com/ShadowAmitendu/PlacementResume
  - url: https://placement-resume.vercel.app/
    label: Live Site
image: /images/placementresume-draft.png
---
# PlacementResume

## Overview

PlacementResume is a 100% client-side, Microsoft Word-inspired WYSIWYG resume builder designed specifically for campus placements, technical roles, and professional applications.

The application provides a comprehensive document-editing experience directly within the browser, allowing users to create, customise, format, and export professional resumes without requiring an account, backend server, or external document-processing service.

Unlike conventional resume generators that offer a limited collection of templates and predefined layouts, PlacementResume provides a flexible editing environment with detailed control over typography, section arrangement, tables, colours, spacing, and document formatting.

A major focus of the project is accurate A4 document rendering. It combines bundled LaTeX Computer Modern fonts, interactive editing controls, automatic pagination, and print-specific styling to produce clean, professional-looking resumes.

## The Problem

Creating a professional resume involves considerably more than entering personal information and listing qualifications.

Maintaining consistent typography, section alignment, spacing, page dimensions, and content hierarchy can become challenging, particularly when preparing resumes for campus placements and technical positions.

Traditional word processors provide extensive formatting capabilities but may require considerable manual effort to maintain consistent document layouts. On the other hand, many online resume builders restrict customisation to predefined templates or depend on backend services and user accounts.

Another challenge is preserving an editable version of a resume after exporting it as a PDF. Conventional PDF exports generally separate the final document from the original editing state, making subsequent modifications inconvenient.

PlacementResume was developed to explore a more flexible approach: combining the familiarity of a word processor with the precision of a dedicated resume editor.

## Key Features

### 1. Microsoft Word-Inspired Editing Experience

The application uses a Fluent UI-inspired ribbon interface that organises editing functionality into familiar document-editing categories.

The ribbon contains six primary tabs:

- **File:** Provides document-related operations, import, export, and backup functionality.
- **Home:** Contains common text formatting and editing controls.
- **Insert:** Provides options for adding different content blocks.
- **Layout:** Contains document layout and formatting controls.
- **Design:** Provides typography, accent themes, and visual styling options.
- **View:** Provides document viewing and zoom-related controls.

The ribbon can be collapsed to provide more workspace, and the application supports Light and Dark UI themes while retaining a print-white A4 document canvas.

### 2. Advanced Typography and Visual Customisation

Typography plays an important role in professional document presentation. PlacementResume provides extensive font and styling options to accommodate different resume designs.

Its typography system includes:

- More than 20 font options.
- Bundled Computer Modern (CMU) LaTeX fonts.
- Classic serif fonts such as Times New Roman, Georgia, and Garamond.
- Modern sans-serif fonts such as Inter, Roboto, Open Sans, Lato, Calibri, and Verdana.
- Eleven predefined accent colour themes.
- Sixteen section-heading marker styles.
- Twelve table-style presets.

The accent themes include Classic Black, Navy Blue, Burgundy Red, Forest Green, Slate Grey, Teal, Deep Purple, Emerald Green, Vibrant Violet, Crimson Red, and Warm Amber.

These options allow users to customise the visual identity of their resumes without manually editing stylesheets.

### 3. Flexible Block-Based Content Editor

Instead of restricting users to a fixed document structure, PlacementResume uses a flexible block-based editing model.

Users can add, duplicate, delete, and rearrange different types of content sections.

Supported content blocks include:

- Text sections.
- Tables.
- Bulleted and numbered lists.
- Dividers.

The rich-text editing functionality supports bold, italic, underline, strikethrough, subscript, superscript, inline code, small caps, font sizing, text colours, highlight colours, and paragraph alignment.

Drag-and-drop interactions allow users to rearrange sections according to their preferred resume structure.

This approach makes it possible to create different resume layouts without depending on a single predefined template.

### 4. Interactive Table Editor

Tables are particularly useful for presenting academic qualifications, technical skills, certifications, and other structured information.

PlacementResume provides an interactive table editor with several customisation capabilities.

Users can:

- Resize columns by dragging column dividers.
- Double-click dividers to balance column widths.
- Insert and delete rows.
- Insert and delete columns.
- Access editing actions through hover controls and right-click context menus.
- Enable or disable vertical column borders.
- Apply predefined table styles.

The availability of multiple table presets, including Standard Grid, LaTeX Booktabs, Word Clean, Minimal, Alternating Stripes, and Rounded Modern, provides additional control over document presentation.

### 5. Resume Header, Media and Declaration

The application also supports specialised resume components beyond ordinary text and tables.

These include:

- Editable personal information and contact headers.
- Icon-based links for platforms such as GitHub, LinkedIn, and personal websites.
- Profile photograph uploading and cropping.
- Automatic phone number formatting.
- A declaration section.
- Handwritten signature cleanup.

These features help users prepare a more complete professional document without having to rely on separate editing tools.

### 6. A4 Pagination and Smart Page Fit

One of the central engineering considerations in PlacementResume is maintaining accurate document dimensions and page boundaries.

The application provides a live A4 document canvas using standard dimensions of 210 mm × 297 mm.

Its pagination system supports:

- Live A4 document rendering.
- Automatic page breaks when content extends beyond the available page area.
- Automatic multi-page resume layouts.
- A Fit Signature to 1 Page option that tightens formatting when content slightly exceeds a single page.
- Configurable margins and spacing.
- Live tracking of the active page and total page count.
- Word and character counts.
- Zoom controls ranging from 30% to 200%.
- Find and Replace functionality.

The document canvas is designed to remain visually consistent with the final printed output, reducing the difference between the editing experience and the exported document.

### 7. PDF Import and Lossless Resume Recovery

One of the distinctive features of PlacementResume is its approach to preserving editable resume data during PDF export.

When a resume is exported through the application, its structured resume JSON is embedded into the PDF metadata using the `RSBLD::` marker.

This allows PDFs generated by PlacementResume to carry their original editing state alongside the visible document.

When such a PDF is imported again, the application can recover the embedded resume data instead of relying exclusively on extracting and reconstructing text from the PDF.

For external PDFs that do not contain this embedded state, the application provides a separate parsing workflow.

The PDF import system supports:

- PDF.js-based text extraction.
- Built-in heuristic parsing.
- Chrome built-in AI through `window.ai`, where available.
- User-provided Google Gemini API keys for AI-assisted PDF parsing.

This distinction between recovering an application's original structured data and parsing an external document makes the import workflow particularly useful.

### 8. Import, Export and Project Backups

PlacementResume provides multiple formats for importing and exporting resume data.

Supported formats include:

- `.rsbld` project backups.
- `.resumeBuilder` legacy files.
- `.json` data files.
- `.html` documents.
- `.pdf` resumes.
- URL-based imports through `#import=` hashes.

The application also supports native browser printing through dedicated `@media print` styling.

This allows users to maintain editable project backups while generating conventional PDF documents for applications and placement submissions.

### 9. Browser Auto-Save and Undo/Redo

To prevent accidental loss of editing progress, PlacementResume includes local browser persistence.

The application automatically saves changes to browser `localStorage`.

It also provides keyboard-based editing shortcuts:

- `Ctrl/Cmd + S` for saving.
- `Ctrl/Cmd + Z` for undo.
- `Ctrl/Cmd + Y` for redo.
- Up to 60 snapshots of undo/redo history.
- Find and Replace using `Ctrl/Cmd + F` and `Ctrl/Cmd + H`.
- Zoom controls using keyboard shortcuts.

This makes the editing experience more convenient and reduces the need for manual backup operations during regular use.

### 10. Responsive Desktop and Mobile Support

Although the application is designed around an A4 document-editing experience, its interface also accommodates smaller screens.

Responsive functionality includes:

- Automatic fit-to-screen document scaling.
- Touch-friendly controls.
- Horizontally scrollable ribbon groups.
- Responsive dialogs.
- Adaptation to different viewport sizes.

The document remains based on standard A4 dimensions while the surrounding interface adjusts to the available screen space.

## Technical Architecture

PlacementResume follows a client-side architecture built around React and TypeScript.

The application uses a component-oriented structure to separate document editing, ribbon navigation, dialogs, rendering, and supporting utilities.

The main application components are organised into the following areas:

- **Components:** Contains the application interface, modal dialogs, resume editor, A4 canvas, section renderers, and ribbon interface.
- **Constants:** Maintains typography options, themes, table presets, and the default placement resume template.
- **Context:** Manages shared resume state, editing operations, keyboard shortcuts, persistence, and import/export functionality.
- **Fonts:** Contains bundled Computer Modern font files and their associated SIL Open Font License.
- **Hooks:** Provides reusable application logic, including undo/redo history.
- **Styles:** Defines Fluent UI themes, font declarations, document layout, and print-specific styling.
- **Types:** Defines the TypeScript data models used throughout the application.
- **Utilities:** Handles PDF extraction, parsing, sanitisation, migration, document metrics, and table-related operations.
- **Tests:** Contains unit tests implemented using Vitest and jsdom.

This organisation helps keep the application's editing functionality modular and makes individual features easier to maintain and extend.

## Technology Stack

**Core Development**
- React 19
- TypeScript
- Vite

**UI and Styling**
- Fluent UI React Components
- Fluent UI React Icons
- Tailwind CSS v4

**Interactions**
- @dnd-kit/core
- @dnd-kit/sortable

**Document Processing**
- pdfjs-dist
- Browser localStorage
- Native browser printing

**Testing**
- Vitest
- jsdom

## Privacy and Client-Side Architecture

A major architectural decision behind PlacementResume is to avoid requiring a backend server for its core functionality.

Resume editing, local storage, project backup generation, PDF text extraction, and local resume parsing are performed directly within the browser.

External network requests are limited to specific operations:

- Loading selected Google Fonts, including Inter, Roboto, Open Sans, and Lato.
- Sending PDF parsing requests when a user explicitly provides their own Google Gemini API key.

This architecture reduces infrastructure requirements and keeps the primary resume editing workflow within the user's browser.

It also means that locally stored resume data remains dependent on the browser's storage and the device being used.

## Development Challenges and Engineering Decisions

Several engineering considerations shaped the development of PlacementResume.

**Document Rendering and Pagination**

A resume editor must balance an interactive editing interface with the physical constraints of a printed document. Maintaining accurate A4 dimensions, page boundaries, and consistent spacing requires careful coordination between browser rendering and print-specific CSS.

**Rich-Text Editing**

Providing flexible formatting while maintaining a predictable document structure requires a structured editing model. The block-based approach makes it possible to manage different content types and support operations such as duplication, deletion, and reordering.

**PDF State Preservation**

A conventional PDF export does not inherently preserve the original structure of an editable application. Embedding structured resume data into PDF metadata provides a recovery mechanism for documents exported from PlacementResume.

**Client-Side Architecture**

Removing the backend introduces additional responsibilities for browser-side state management, persistence, file processing, and error handling. The project addresses these requirements through dedicated context, hooks, and utility modules.

**Responsive Document Editing**

The interface needs to remain usable on smaller screens without changing the actual dimensions of the A4 document. Automatic scaling and responsive ribbon controls help accommodate different viewport sizes.

## Getting Started

The application can be run locally using the following commands:

```bash
# Install dependencies
npm install

# Start the development server
npm run dev

# Run TypeScript checks
npm run typecheck

# Run unit tests
npm test

# Build for production
npm run build

# Preview the production build
npm run preview
```

The development server is available at `http://localhost:5173`.

## Future Scope

Potential areas for further development include:

- Additional professional resume templates.
- More advanced document layout controls.
- Improved PDF import compatibility for complex external resumes.
- Additional typography and formatting presets.
- Expanded accessibility support.
- Further improvements to mobile editing.
- Additional export and document interoperability options.

## Conclusion

PlacementResume is more than a basic resume generator. It is an exploration of building a browser-based document editor that combines the flexibility of a word processor with the specific formatting requirements of professional resumes.

By integrating rich-text editing, drag-and-drop document composition, A4 pagination, PDF state recovery, local persistence, and client-side processing, the project demonstrates practical application development across frontend engineering, document rendering, browser APIs, and file processing.

The project also explores how complex document-editing functionality can be delivered without introducing a dedicated backend infrastructure.

**Source Code:** [GitHub - PlacementResume](https://github.com/ShadowAmitendu/PlacementResume)
