---
layout: base.njk
draft: false
featured: false
title: Journal App
headerTagline: A personal journaling workspace with rich notes, mood tracking
  and AI assistance.
description: A feature-rich Windows journaling application built with WinUI 3
  and .NET 8, combining block-based note editing, mood tracking, audio notes, AI
  assistance, backup and GitHub synchronisation in a native desktop experience.
date: 2026-06-07
order: 3
projectType: desktop
platforms:
  - Windows
projectStatus: maintained
role: Solo Developer
context: Personal Project
duration: 1 Month
stack:
  - C#
  - .NET 8
  - WinUI 3
  - Windows App SDK
highlights:
  - Rich block-based journaling editor.
  - Customisable journal covers with local images and Unsplash search.
  - Mood tracking with native WinUI Canvas visualisations.
  - Audio notes. - Local and cloud backup support.
  - GitHub synchronisation.
  - Integrated AI chat assistant.
  - Distraction-free Zen writing mode.
links:
  - label: GitHub
    url: https://github.com/ShadowAmitendu/JournalApp
image: /images/journal-app-draft.png
imageAlt: JournalApp Windows desktop journaling interface featuring a rich note
  editor and journal workspace.
---
# Journal

JournalApp is a Windows desktop journaling application designed to provide a personal space for writing, recording thoughts, tracking moods and maintaining daily reflections. Built with **WinUI 3, Windows App SDK and .NET 8**, the application combines a native Windows interface with modern journaling features, multimedia support, backup capabilities and integrated AI assistance.

Rather than functioning as a basic text editor, JournalApp brings together different forms of personal documentation in one workspace. Users can write structured journal entries, attach visual content, record audio notes, monitor their moods and use an AI assistant while maintaining a dedicated environment for personal writing.

## Project Overview

The application focuses on making digital journaling more flexible and expressive. Journal entries can contain different types of content through a block-based editing experience, while visual and audio features allow users to document experiences beyond plain text.

The project also explores how native Windows application development can be combined with cloud-connected services, AI-assisted functionality and personal data management.

## Core Features

### 1. Rich Block-Based Journal Editor

JournalApp includes a block-based note editor that supports structured journal entries instead of restricting users to a single plain-text field.

The editing experience is designed to accommodate different types of written content and make entries more expressive and organised.

### 2. Journal Covers and Hero Images

Journal entries can be enhanced with hero or banner images.

Users can:

* Select images stored locally on their device.
* Search for suitable images through Unsplash.
* Configure an Unsplash Access Key through the application settings or an environment variable.

This allows journal entries to have a more visual identity and makes the journal workspace more personalised.

### 3. Mood Tracking and Statistics

The application includes mood-tracking functionality to help users record their emotional state alongside their journal entries.

Mood statistics are rendered using the native **WinUI Canvas**, providing a Windows-native approach to visualising mood-related information.

This feature extends journaling beyond written reflections by introducing a visual way to review recorded moods.

### 4. Audio Notes

JournalApp supports audio notes, allowing users to capture information through audio in addition to written entries.

This provides another way to document thoughts and experiences when typing is not convenient.

### 5. Backup and GitHub Synchronisation

Personal journal data is important, so the application includes multiple data-management capabilities.

The project supports:

* Local backup.
* Cloud backup.
* GitHub synchronisation.

These features are intended to provide additional ways to preserve and manage journal data.

### 6. Integrated AI Chat Assistant

JournalApp includes an integrated AI chat assistant within the journaling environment.

This introduces AI-assisted interaction as part of the writing workspace, allowing users to access conversational assistance without treating the journal as only a traditional text editor.

### 7. Zen Writing Mode

The application includes a dedicated Zen writing mode focused on providing a more distraction-free writing experience.

It complements the feature-rich editing environment with a mode intended for users who want to concentrate on writing and reflection.

## Technical Architecture and Technologies

JournalApp is developed as a native Windows desktop application using Microsoft's modern Windows application development ecosystem.

**Primary technologies:**

* **C#:** Main application programming language.
* **.NET 8:** Application runtime and development framework.
* **WinUI 3:** Native Windows user interface framework.
* **Windows App SDK:** Windows application platform and supporting APIs.

The project combines native Windows UI components with integrations for external services such as Unsplash and GitHub.

## Development Objectives

The project explores several areas of application development:

* Building a modern Windows desktop application using WinUI 3.
* Creating a structured and flexible note-editing experience.
* Integrating visual and audio content into a journaling workflow.
* Implementing mood tracking and native data visualisation.
* Exploring AI-assisted functionality in a desktop application.
* Supporting backup and synchronisation workflows.
* Managing external service configuration and application secrets.

## Configuration

JournalApp supports Unsplash integration for cover-image discovery.

Users can configure the Unsplash Access Key in either of two ways:

1. Enter the access key through the application's Settings interface.
2. Set the `UNSPLASH_ACCESS_KEY` environment variable before launching the application.

## Running the Project

**Prerequisites:**

* Windows 10 (build 17763 or later) or Windows 11.
* .NET 8 SDK.
* Windows App SDK and the appropriate Visual Studio 2022 development workload.

Clone the repository and open the solution in Visual Studio 2022. Restore the required dependencies, configure any necessary external service credentials and run the application.

## Conclusion

JournalApp is an exploration of building a feature-rich native Windows application around personal journaling. By combining structured note editing, mood tracking, audio notes, backup and synchronisation, AI assistance and a distraction-free writing mode, the project aims to make digital journaling a more complete experience.

The project also provides practical experience with **C#, .NET 8, WinUI 3 and Windows desktop application development**, alongside the integration of external services into a native application.
