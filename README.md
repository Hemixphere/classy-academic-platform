![Classy Preview](./classy_preview.jpg)

# Classy — Cross-Platform Course & Institutional Academic Management Platform

An offline-first, multi-role mobile & organizational platform built with **React Native, TypeScript, and Firebase** to streamline university-wide academic operations, supporting full institutional hierarchy (**Dean, Head of Department / HoD, Faculty, and Academic Administration**) alongside course management, real-time attendance analytics, automated score distribution tracking, and cloud data synchronization.

## Problem
University faculties and academic leadership often rely on fragmented spreadsheets and manual attendance sheets, making real-time student performance tracking, departmental oversight, and offline classroom management difficult.

## Architecture & Tech Stack
- **Frontend:** React Native, TypeScript
- **Local Persistence (Offline-First):** SQLite / AsyncStorage
- **Cloud Backend & Sync:** Firebase (Firestore, Authentication, Role-Based Access Control)
- **Analytics:** Automated attendance percentages, departmental oversight, and score distribution visualizations

## Key Features
- **Full Organizational & Role-Based Hierarchy:** Dedicated workflows and oversight permissions for **Deans**, **Heads of Department (HoD)**, **Faculty Members**, and **Academic Administrators** across faculties and departments.
- **Offline-First Classroom Mode:** Record attendance and grades without internet connectivity; automatic background sync when online.
- **Real-Time Attendance Analytics:** Instant calculation of attendance thresholds and student eligibility.
- **Automated Score Distribution:** Track quizzes, midterms, finals, and lab evaluations with automated grading summaries.
- **Multi-Course & Multi-Department Management:** Manage multiple semesters, sections, departments, and student rosters seamlessly.
