---

🧠 Sphere Assist

AI-Powered Multimodal Scheduling, Navigation & Indoor Assistance Agent for the Visually Impaired


---

📌 Overview

Sphere Assist is a real-time multimodal AI Live Agent designed to assist visually impaired individuals in managing daily schedules, navigating both indoor and outdoor environments, and interacting with surrounding physical objects using voice interaction and computer vision.

The system transforms traditional scheduling applications into an intelligent assistive platform capable of:

Understanding voice commands

Reading schedules aloud

Detecting surrounding objects

Reading printed text on household items

Guiding users to indoor rooms

Providing outdoor GPS navigation

Detecting obstacles

Offering real-time spoken directions


Sphere Assist integrates with
Google Maps Platform
to guide users toward scheduled destinations through live route navigation.


---

🚨 Problem Statement

Visually impaired individuals often face challenges in:

Managing time-based activities independently

Navigating safely inside homes

Moving toward scheduled destinations outdoors

Identifying household objects

Reading printed information such as:

Medicine labels

Food packaging

Appliance buttons

Room labels



Existing assistive technologies address these issues separately, creating fragmented user experiences.

Sphere Assist unifies:

Scheduling

Environmental awareness

Navigation

Object detection

Text reading


into one intelligent real-time assistive system.


---

💡 Solution

Sphere Assist introduces a multimodal AI agent capable of:

Seeing using camera input

Listening to voice commands

Speaking contextual feedback

Detecting indoor obstacles

Recognizing household objects

Reading printed text on items

Navigating users toward scheduled events

Guiding safe indoor mobility


Users can interact naturally with the system using commands such as:

Read my schedule
Guide me to the kitchen
Take me to my appointment
What is in front of me?
Read this label
Navigate me home


---

✨ Key Features

🔊 Voice-Based Schedule Management

Create, update, and query scheduled events through natural speech interaction.

🏠 Indoor Home Assistance

Guides visually impaired users safely within indoor environments such as:

Kitchen

Bedroom

Living room

Exit doors

Hallways


🧾 Household Text Reading

Reads printed text from:

Food packaging

Medicine containers

Appliance controls

Product labels


using Optical Character Recognition (OCR).

📷 Object Detection

Detects surrounding physical objects such as:

Furniture

Doors

Walls

Tables

Stairs

Obstacles


and provides real-time verbal descriptions.

🗺️ Outdoor Navigation

Guides users toward geotagged scheduled locations using integrated GPS mapping.

🧭 Real-Time Spoken Directions

Provides continuous navigation instructions while moving.

⚠️ Obstacle Detection

Warns users of nearby hazards and suggests safer movement paths.

🔄 Interruptible Interaction

Users can interrupt navigation or request contextual assistance at any time.


---

🏗️ System Architecture

The system consists of:

Mobile Application Interface

Voice Processing Module

Vision Processing Module

Schedule Management Database

Indoor Assistance Engine

Navigation Engine

Mapping Integration

Cloud Backend Services


All backend services are deployed on Google Cloud Platform.


---

⚙️ Technologies Used

Multimodal AI Models

Speech Recognition

Computer Vision

Optical Character Recognition

GPS Location Services

Cloud Computing

Mobile Application Development



---

📋 Functional Requirements

Accept voice commands

Capture camera input

Detect surrounding objects

Read printed text

Retrieve schedules

Determine GPS location

Generate navigation routes

Provide spoken guidance



---

📈 Expected Outcomes

Increased independence for visually impaired users

Improved time management

Safer indoor and outdoor mobility

Enhanced interaction with household environments

Reduced reliance on third-party assistance



---

▶️ Spin-Up Instructions

1. Clone Repository

git clone https://github.com/FarisShikuku/sphere-assist.git
cd sphere-assist

2. Install Dependencies

npm install

3. Configure Environment Variables

Create a .env file and include:

GOOGLE_MAPS_API_KEY=your_api_key
GEMINI_API_KEY=your_api_key

4. Run Application

npm start


---

☁️ Cloud Deployment

Backend services are deployed on Google Cloud Platform to support:

Real-time multimodal processing

Voice recognition

Object detection

Navigation services



---

📹 Demo

A live demonstration video showing:

Schedule reading

Indoor navigation

Object detection

Label reading

Outdoor GPS guidance




---

📜 License

This project is developed for


---

