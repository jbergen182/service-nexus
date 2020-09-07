# Service Nexus

Service Nexus is a comprehensive orchestration framework designed to manage complex application services, automate user data synchronization, and streamline sophisticated UI and testing workflows. It acts as the central hub for managing application logic, data integrity, user interface presentation, and comprehensive quality assurance.

## ✨ Features

*   **Service Orchestration:** Provides a core system for orchestrating various application services using core backend gates and plugins.
*   **User Data Synchronization:** Includes dedicated services for managing and synchronizing critical user data.
*   **API and Data Management:** Defines structured API schemas and manages tag search parameters for efficient data retrieval.
*   **Advanced UI Components:** Offers robust UI components (including sidebar navigation, popovers, and drag-and-drop examples) for complex application interfaces.
*   **Telemetry and Monitoring:** Integrates a telemetry collector for monitoring service performance and application health.
*   **Extensive Testing Workflows:** Features a deep suite of testing modules, including End-to-End (E2E), promise, serialization, and microphone testing, ensuring system reliability.
*   **Utility Functions:** Provides specialized utility functions for status notifications (e.g., `status_badge_tone`, spinners).

## 🏗️ Structure Highlights

The repository is divided into core operational files, functional services, and dedicated testing routines:

### Core Logic & Services
*   `src/core/*`: Houses the backend gate mechanisms and core system plugins for application functionality.
*   `src/services/*`: Contains critical business logic, such as the `user_data_sync_service`, `org_settings_service`, and `telemetry_collector`.
*   `src/data/*`: Defines essential data schemas (`api_schema.ts`, `tag_search_parameters.ts`).

### User Interface Components
*   `src/ui/*`: Manages all user-facing elements, including application sidebars, popovers, drag-and-drop examples, and general browser controls.

### Testing Suite
*   The test directory contains focused modules for reliable execution:
    *   E2E Flow Testing (e.g., `taskpool_e2e_test.ts`)
    *   Promise and Serialization stability testing.
    *   Data access layer testing (`postgrest_client_tests.ts`).
    *   Media input testing (e.g., host microphone recorder tests).

## 🚀 Setup

This repository is a service-oriented Node/TypeScript project.

**Prerequisites:**
*   Node.js environment.
*   npm or Yarn package manager installed.

**Installation:**
1. Clone the repository:
   ```bash
   git clone https://github.com/jbergen182/service-nexus.git
   cd service-nexus
   ```
2. Install dependencies:
   ```bash
   npm install
   ```

**Usage:**
Run the application entry point or dedicated test suites (found in the `/tests` directory) to interact with the services and test the orchestrated workflows.