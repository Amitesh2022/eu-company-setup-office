# Project name

EU Company Setup Office

## One-sentence benefit

Gives founders one clear place to manage company setup work across Europe.

## Live demo

[Watch the product demo](docs/demo.webm).

## Screenshots

![Product screen](docs/screenshot.png)

## Main features

- Search company setup cases.
- Add a new setup task.
- Move tasks from draft to review and approval.
- Open founder guidance on a separate page.

## Technology used

Vue runs the browser experience. Java and Spring Boot provide the shared service.

## Installation instructions

Install Node.js 24 and Java 21. Run `cd backend && mvn spring-boot:run`, then `npm ci && npm run dev` in another terminal.

## Commercial licensing/contact

No commercial licence is included. Contact Amitesh2022 through GitHub to discuss permitted use.

## Business problem and users

Starting a company across borders can involve many forms, owners and decisions. Founders, business advisers and company service offices can keep that work understandable here.

## Key workflows

Review setup cases, search for work, add a missing step, move a case toward approval and read founder guidance.

## Vue highlights

Vue keeps pages, filters, progress and shared information in step. A central store and automated checks support reliable changes.

## Java backend highlights

Spring Boot has real list, search, create and update endpoints. It checks information, returns clear errors, provides a health check and includes Java tests.

## Architecture and state flow

The Vue screen asks the Java service for shared records. Saved changes return from the service and update the view.

## Accessibility and responsive behaviour

Clear labels, keyboard controls, readable status text and flexible layouts support phones and tablets.

## Verification commands

Run `npm test`, `npm run build` and `cd backend && mvn test package`.

## Project structure

`src` holds Vue pages and shared state, `backend` holds Java, and `docs` holds the media.

## Tradeoffs

The example uses in-memory records. A live service would connect to company registers and secure identity services.

## Roadmap

Add document upload, country checklists, electronic signatures and several languages.
