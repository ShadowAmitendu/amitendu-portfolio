---
layout: base.njk
draft: false
featured: false
title: A Simple Timetable
headerTagline: An interactive, responsive timetable with live class tracking,
  section filtering and A4 PDF export.
description: A personal and college classmates ease of access of our current
  timetable without opening pdfs
date: 2026-01-21
order: 100
projectType: academic
platforms:
  - Web
projectStatus: maintained
role: Solo
context: Academic / Personal Project
duration: 1 Month
stack:
  - React 19
  - TypeScript 5.9
  - Vite 8
  - IBM Carbon Design System
  - jsPDF
  - html2canvas
  - Vitest
links:
  - label: GitHub
    url: https://github.com/ShadowAmitendu/TimeTable/
image: /images/a-simple-timetable-draft.png
---
# BCA 7th Semester Timetable

An interactive, responsive class timetable web application developed for **BCA 7th Semester at Techno India (Hooghly Campus)**. The application provides a structured and convenient way to view weekly class schedules, switch between sections, filter elective subjects, identify faculty sessions and track ongoing classes.

Built using **React 19, TypeScript, Vite 8 and the IBM Carbon Design System**, the project focuses on usability, responsive layouts, accurate timetable representation and convenient printing.

Although originally created for a specific academic semester and classroom, the application has been structured to make it reusable. Other students and institutions can fork the repository and customise the timetable for their own campus, department, course or semester.

## Project Overview

Managing a class timetable becomes more complicated when multiple sections, elective groups, faculty members and laboratory sessions need to be represented together.

This project addresses that problem through an interactive timetable interface that allows users to switch between different views without navigating between separate pages.

The timetable was originally configured for:

* **Institution:** Techno India (Hooghly Campus)
* **Course:** Bachelor of Computer Applications (BCA)
* **Semester:** 7th Semester
* **Room:** 302
* **Sections:** Alpha (α) and Beta (β)

The application provides both a traditional weekly timetable matrix and a mobile-friendly agenda representation.

## Core Features

### 1. IBM Carbon Design System

The application uses the IBM Carbon Design System to provide a consistent and structured user interface.

Its interface is built with:

* `@carbon/react`
* `@carbon/icons-react`
* `@carbon/styles`
* Inter typography
* Geist Mono typography

Users can switch between two Carbon themes:

* **Carbon White:** Light interface.
* **Carbon Gray 100 (`g100`):** Dark interface.

Theme changes are applied instantly, while the print layout maintains a white background for clean document output.

### 2. Section Switching

The timetable supports three different section views:

* **Both:** Displays Alpha and Beta sections together.
* **Section α:** Displays only Alpha.
* **Section β:** Displays only Beta.

The timetable engine automatically handles horizontal and vertical cell merging through `colSpan` and `rowSpan`.

This allows shared classes and combined timetable slots to be represented without unnecessarily duplicating information.

Page titles also update dynamically according to the selected section.

### 3. Elective Filtering

The application supports two elective groups:

* **Elective A:** `BCAC701A + BCAC791A`
* **Elective B:** `BCAC701B + BCAC791B`

Users can switch between elective groups to view the relevant schedule.

Combined elective slots are resolved automatically by the timetable engine, keeping the displayed timetable consistent with the selected elective configuration.

### 4. Interactive Faculty Highlighting and Filtering

Faculty information is available through the header dropdown and the bottom faculty legend.

Users can hover over or click a faculty member to highlight their corresponding classes.

When a faculty member is selected:

* Matching timetable cells are highlighted.
* Non-matching cells are visually dimmed.
* The relationship between faculty members and scheduled classes becomes easier to identify.

This is particularly useful when reviewing the weekly schedule of a specific faculty member.

### 5. Live Class Tracking

The application includes a live timetable tracking feature.

It automatically identifies and highlights:

* The current weekday.
* The active period column.
* The currently ongoing class.

An animated-style `LIVE` indicator identifies the ongoing session and refreshes every 30 seconds.

A development-only simulation toggle is also available through `npm run dev`, allowing the live timetable behaviour to be tested without waiting for the actual scheduled class time.

### 6. Responsive Mobile Layout

The application adapts its timetable presentation according to screen size.

On desktop, users get the full weekly matrix grid.

On smaller screens, the application automatically switches to **Agenda Cards**, presenting classes in a day-by-day format that is easier to read on mobile devices.

A side navigation option allows users to switch back to the full Matrix Grid when required.

This ensures that the timetable remains usable across different screen sizes rather than simply shrinking the desktop table.

### 7. Print Preview and A4 Landscape PDF Export

The project includes a dedicated print preview interface designed for generating clean timetable documents.

Users can open the print preview using `Ctrl + P` / `Cmd + P` or the Print Preview control.

The print layout uses an A4 landscape format with a Carbon White theme.

Available print options include:

* Show or hide faculty information and legends.
* Show or hide the section column.
* Export the timetable directly as a PDF.
* Print using the browser's native print functionality.

PDF generation uses `jsPDF` and `html2canvas`, which are loaded on demand.

The application also uses dedicated `@media print` styling to produce a clean printed timetable, including properly handled empty cells.

### 8. Persistent User Preferences

The application stores user preferences in browser `localStorage`.

The following settings are preserved:

* Selected section.
* Selected elective group.
* Selected visual theme.

This means users do not need to reconfigure their preferred timetable view every time they open the application in the same browser.

## Customisation and Reusability

One of the project's important design considerations is making the timetable reusable beyond its original academic configuration.

The application separates timetable data, institutional metadata, faculty information, time slots and presentation logic.

Users can adapt it by modifying the following files:

The weekly schedule supports different slot states, including:

* Regular classes.
* Break periods.
* Empty slots.
* No-class periods.
* Holidays.

This data-driven approach makes it easier to reuse the application for another institution or academic schedule without rewriting the main interface.

## Technical Implementation

### Frontend Architecture

The application is developed using React 19 and TypeScript 5.9, with Vite 8 providing the development server and production build process.

The main application shell is responsible for coordinating the Carbon theme, application state and different timetable views.

Major interface components include:

* **CarbonHeader:** Application header, dropdown controls and mobile side navigation.
* **TimetableGrid:** Weekly matrix, mobile agenda cards and print sheet.
* **PrintPreviewModal:** A4 landscape preview and PDF export.
* **LegendFooter:** Faculty filtering, routine date and laboratory legend.
* **SiteFooter:** Copyright and institutional attribution.

### Timetable Processing Engine

The timetable engine is responsible for processing schedule data and preparing it for display.

Its responsibilities include:

* Resolving elective combinations.
* Handling Alpha and Beta section data.
* Calculating horizontal and vertical cell merging.
* Mapping subjects to visual tokens.
* Supporting faculty-based filtering.

Separating this logic from the UI makes the timetable easier to maintain and test.

### Testing

The project uses **Vitest** with `jsdom` for automated testing.

The timetable engine has a dedicated test file:

`src/__tests__/timetableEngine.test.ts`

This provides a foundation for validating timetable processing logic independently of the visual interface.

## Technology Stack

## Deployment and Continuous Integration

The application is deployed through **GitHub Pages**.

The repository includes a GitHub Actions workflow at:

`.github/workflows/deploy.yml`

Whenever changes are pushed to the `main` branch, the workflow automatically:

1. Installs project dependencies using `npm ci`.
2. Runs TypeScript type checking.
3. Executes automated tests.
4. Generates the production build.
5. Deploys the generated `dist/` directory to GitHub Pages.

The Vite configuration uses a relative base path (`./`), allowing the application to work when deployed under a repository subpath.

## Running the Project Locally

**Prerequisites:**

* Node.js and npm.
* Git.

Clone the repository:

Install dependencies:

Start the development server:

The application will be available at:

`http://localhost:5173`

Other available commands:

## Project Objectives

The project was developed to:

* Make academic timetable information easier to access.
* Provide a single interface for multiple class sections.
* Simplify elective and faculty-based timetable navigation.
* Make ongoing classes identifiable through live tracking.
* Provide a responsive experience for desktop and mobile users.
* Support convenient A4 landscape printing and PDF generation.
* Demonstrate reusable, data-driven frontend architecture.
* Explore modern React development with TypeScript and a professional design system.

## Conclusion

The BCA 7th Semester Timetable demonstrates how a static academic routine can be transformed into an interactive and reusable web application.

By combining section and elective filtering, faculty highlighting, live class tracking, responsive layouts and PDF export, the project provides a more practical way to access and manage class schedules.

It also demonstrates practical experience with **React, TypeScript, component-based architecture, data processing, responsive UI development, automated testing and CI/CD deployment**.
