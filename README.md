# MediConnect

**A Flutter prototype for connecting patients with doctors: sign up, pick a specialist, and start a consultation chat.**

MediConnect imagines the first minutes of a telemedicine experience: a patient creates an account, sees which doctors are available, taps one, and starts describing their symptoms in a chat. It is a complete, navigable flow from splash screen to conversation.

> **Status:** UI prototype. Doctors and chat replies are demo data and there is no backend or real authentication yet.

---

## Why this app exists

In many places, seeing a doctor means travel, long waits and time off work, and for a minor concern that cost can be enough to put people off getting advice at all. A simple mobile app where a patient can reach a doctor by chat can lower that barrier.

MediConnect explores the patient side of that idea and keeps the experience calm and simple: a clean teal theme, plain language, helpful validation messages and very few taps between opening the app and talking to a doctor.

## What it could be used for

- The front end of a telemedicine or clinic-booking service
- A template for any "directory then detail then chat" app (tutors, mechanics, legal advice, mentors)
- A portfolio example of a multi-screen Flutter app with forms and navigation

## Features

- **Splash screen** that hands over to login automatically after 3 seconds
- **Registration** with full name, email, phone number, password and confirm-password
- **Login** with a show/hide password toggle
- **Form validation with friendly messages**, for example a valid email, a phone number of at least 10 digits, a password of at least 6 characters, and matching passwords
- **Available Doctors list** with five specialties (General Practitioner, Cardiologist, Pediatrician, Dermatologist, Psychiatrist), ratings and a prompt to tap to consult
- **Consultation chat** that opens with a greeting from the chosen doctor and shows a simulated typing delay before a reply
- **Logout** that clears the navigation stack so the back button cannot return to a signed-in screen
- **One app-wide theme** (teal colours, rounded inputs and buttons) defined in a single place

## How it works

The app is built around **named routes**: a route table in `main.dart` maps `/`, `/login`, `/register`, `/home` and `/chat` to their screens. The selected doctor is passed to the chat screen as a route argument, so the chat knows who the patient is talking to.

## Project structure

```
lib/
  main.dart          Theme and route table
  splashscreen.dart  Timed splash that moves to login
  login.dart         Login form with password toggle
  register.dart      Registration form with validation
  home.dart          Doctor list and logout
  chatscreen.dart    Consultation chat with simulated replies
```

## Tech stack

- Flutter and Dart (version constraint is in `pubspec.yaml`)
- Material widgets, named routes, `Form` and `TextFormField` validation, no third-party packages

## Getting started

**Prerequisites:** the [Flutter SDK](https://docs.flutter.dev/get-started/install) and an emulator, device or Chrome.

```bash
git clone https://github.com/AnnieWK/mediconnect.git
cd mediconnect
flutter pub get
flutter run
```

Registration shows a success message and returns you to login; since there is no backend, any valid-looking details will move you through the flow.

## Roadmap / ideas

- Real authentication (for example Firebase Auth)
- Live chat between a patient and a doctor
- Appointment booking, video or voice calls
- Doctor profiles, availability and reviews
- Medical history and prescription records
- Privacy-first handling of patient data

## What this project demonstrates

- A full multi-screen flow using named routes and route arguments
- Form validation and good error messages
- Theming a whole app from one place
- Simulating asynchronous behaviour with `Future.delayed`
- Navigation-stack control (`pushNamedAndRemoveUntil`)

## A note on medical use

This is a design and engineering prototype. It does not give medical advice and must not be used for real patient care.
