# High Level Design

## Overview

This page describes the high level design for the Search and Browse epic, the first epic we will build. It shows the system components identified during high level design and how they communicate, using UML sequence diagrams.

## Why We Chose UML

Our main design question is who talks to whom, and in what order. A UML sequence diagram answers this in one picture, so the whole team can agree on the system components and their messages before we write code. We kept the diagrams simple and readable instead of strictly following every UML rule, because the goal is that every teammate understands the design.

## System Components

| Component | Responsibility |
|---|---|
| Client side search page | What the customer sees. Shows places, takes filters and searches, and validates filters. |
| Server side search API | Receives requests, validates them, sorts the results and prepares what the client shows. |
| Location service | Turns the user's location or an area into coordinates. |
| Back-end database | Stores restaurant and inspection data and answers queries. |

## Sequence Diagrams

<p align="center">
  <img width="60%" alt="HealthyFoodsNYC-ContextDiagram" src="assets/High Level Design (UML).drawio.png" />
</p>

A solid arrow is a request and a dashed arrow is a response. The diagram has three sections.

### 1. Landing Page (messages 1–9)

When the customer opens the page, the client asks the search API for places (1–2). The API asks the location service for the user's location (3–4) and queries the database for nearby places (5–6). The API creates a short list (7) and returns it (8), and the client displays it (9). This first screen needs no input from the customer.

### 2. User Query (messages 10–23)

The customer sets filters (10) and the client validates them (11). If they are invalid, the client shows a validation error (12). If they are valid, it sends a search request (13). The API validates the request (14), converts the area to coordinates with the location service (15–16) and queries the database (17–18). If there are matches, the API sorts them (19) and returns the results (20), and the client displays them (21). If there are none, the API returns an empty result (22) and the customer sees a "no results" message (23).

### 3. User Selection (messages 24–29)

The customer selects a place (24). The client asks the API for it (25). The API fetches the profile from the database (26–27) and returns the details (28), and the client displays the profile (29).