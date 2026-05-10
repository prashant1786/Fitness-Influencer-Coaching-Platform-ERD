# Fitness Influencer Coaching Platform ERD

## Overview

This project contains the **ER Diagram** for an online fitness coaching platform used by fitness influencers and professional trainers to manage clients, sell coaching programs, schedule consultations, track progress, and handle payments.

The platform is designed for scalable online coaching businesses where one or more trainers can support multiple clients through structured fitness and nutrition guidance.

It supports:

- Multiple trainers and clients on a single platform
- Custom coaching programs and consultation packages
- Client subscriptions with start and end dates
- Online consultations and live coaching sessions
- Workout and diet plan assignments
- Weekly check-ins and progress tracking
- Trainer feedback and coaching notes
- Payment and subscription management

---

## Key Features

- One trainer → can coach many clients
- One client → can purchase multiple programs over time
- One program → can be subscribed to by many clients
- One subscription → can have multiple payments
- One subscription → can include sessions, workout plans, and diet plans
- Clients submit weekly check-ins
- Progress metrics store weight, body fat, and body measurements
- Trainers provide structured feedback after each check-in
- Supports both one-time consultations and long-term coaching

---

## System Design Highlights

- Uses a single `users` table with role-based design (`TRAINER`, `CLIENT`, `ADMIN`)
- `subscriptions` acts as the central business entity connecting clients, trainers, and programs
- Clear separation between:
  - Static data (`users`, `programs`)
  - Transactional data (`subscriptions`, `payments`, `sessions`)
  - Coaching data (`workout_plans`, `diet_plans`)
  - Progress data (`check_ins`, `progress_metrics`, `trainer_feedbacks`)

- Distinguishes consultations and live sessions from progress check-ins
- Supports historical records without overwriting previous coaching data
- Practical and normalized design suitable for real-world SaaS applications

---

## Entities Included

- `users`
- `trainer_client_assignments`
- `programs`
- `subscriptions`
- `payments`
- `sessions`
- `workout_plans`
- `diet_plans`
- `check_ins`
- `progress_metrics`
- `trainer_feedbacks`

---

## Files

- `fitness_coaching_er_diagram.png` – ER diagram image
- `README.md` – Project documentation
