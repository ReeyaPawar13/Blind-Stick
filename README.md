# Blind-Stick
Smart Blind Stick is an assistive system for visually impaired people. The hardware uses an Arduino, ultrasonic sensors for obstacle detection, and a water sensor for puddles, with buzzer and vibration alerts. A mobile app enhances the system by providing monitoring, alerts, and better interaction with the smart stick.
# VisionAssist – Smart Blind Stick Monitoring System

## Overview

VisionAssist is a smart assistive system designed to improve safety and mobility for visually impaired individuals. The project combines a **Smart Blind Stick** with a **Guardian Monitoring Web Dashboard** that allows authorized users to monitor the blind user's location, safety alerts, and device status.

The system provides location tracking, obstacle detection logs, emergency alerts, and voice assistance features to help visually impaired individuals move more safely and independently.

---

## Problem Statement

Visually impaired people often face difficulties while navigating environments such as roads, crowded areas, and unfamiliar locations. Traditional sticks help detect nearby obstacles but cannot provide advanced monitoring, alerts, or location tracking.

VisionAssist aims to address this problem by integrating **smart sensors, GPS tracking, and a monitoring dashboard** that enhances safety and emergency response.

---

## Key Features

### 1. Live Location Tracking

Guardians can monitor the blind user's location through a map interface.

### 2. Emergency SOS System

If the user activates the SOS feature on the smart stick, the system sends an alert to the guardian so that help can be provided quickly.

### 3. Obstacle Detection History

The system logs detected obstacles such as:

* Cars
* People
* Animals
* Walls
* Water hazards

This allows guardians to review environmental conditions faced by the user.

### 4. Daily Movement History

The system records **day-wise location and activity history**, enabling guardians to track the user's movement and review safety events.

### 5. Voice Assistant

Blind users can interact with the system using voice commands such as:

* “Where am I”
* “Send SOS”
* “Call guardian”

### 6. Battery Monitoring

The system warns guardians if the smart stick battery level becomes low, ensuring the device remains functional during travel.

---

## Technology Stack

### Frontend

* HTML
* CSS
* JavaScript

### Tools

* VS Code
* GitHub
* Live Server
* Google Maps Embed

### Hardware (Smart Stick)

* Ultrasonic Sensors (Obstacle detection)
* Water Sensor
* Buzzer
* Vibration Motor
* GPS Module
* GSM Module
* Microcontroller (Arduino / ESP32)

---

## Project Structure

```
VisionAssist
│
├── index.html
├── dashboard.html
├── tracking.html
├── emergency.html
├── history.html
├── profile.html
├── voice.html
├── style.css
└── README.md
```

---

## How to Run the Project

1. Download or clone the repository
2. Open the project folder in **VS Code**
3. Install the **Live Server extension**
4. Right-click `index.html`
5. Click **Open with Live Server**

The application will run in your browser.

---

## Future Improvements

* AI-based obstacle detection using camera
* Integration with real GPS data from the smart stick
* Mobile application for guardians
* Advanced analytics for movement and safety monitoring

---

## Project Purpose

This project focuses on developing an **assistive technology system for visually impaired individuals**, helping improve safety, accessibility, and independent mobility.
