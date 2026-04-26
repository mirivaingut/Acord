# Akord Project

Akord is a React-based administration interface for a music school or music teaching studio.

The application combines a polished home page with an interactive audio experience and separate management screens for students, teachers, courses, schedules, and payments.

## Overview

This repository contains a Create React App frontend with:

- A visually styled landing page and navigation UI.
- React Router-based routing between application sections.
- Redux Toolkit state management for students and courses.
- API-driven views for loading school data from external backend endpoints.
- Interactive audio playback on the home page, including keyboard instruments and drum controls.

## Main Sections

- `Home` — an interactive music board with instrument selection and audio controls.
- `Students` — student management and data loading.
- `Teachers` — teacher management.
- `Courses` — course management with backend integration.
- `Schedule` — schedule and timetable management.
- `Payments` — payment management.

## Key Files

- `src/App.jsx` — main layout, navigation bar, and route definitions.
- `src/features/home/Home.js` — interactive musical home experience.
- `src/features/students/MnagerStudents.js` — student listing and API integration.
- `src/features/teachers/ManagerTeachers.js` — teacher management UI.
- `src/features/curses/ManagerCurses.js` — course management view.
- `src/features/schedule/ManagerSchedule.js` — schedule management view.
- `src/features/payments/ManagerPayments.js` — payments view.
- `src/app/store.js` — Redux store configuration with slices for students and courses.

## Run Locally

Install dependencies and start the development server:

```bash
npm install
npm start
```

Open the app in your browser:

```bash
http://localhost:3000
```

## Notes

- Some management pages rely on a backend API at `https://localhost:7273`.
- The current `package.json` includes Create React App dependencies; additional packages may be required such as `react-router-dom`, `react-redux`, `@reduxjs/toolkit`, and `axios`.
- This repo is mainly a frontend prototype for music-school administration and expects external API routes for data management.

## Purpose

The Akord project is a front-end prototype for managing music school operations. It showcases navigation, Redux state handling, API-driven dashboards, and an engaging studio-themed user interface.
