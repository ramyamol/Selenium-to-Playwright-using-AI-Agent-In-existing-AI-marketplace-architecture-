# Selenium to Playwright: Agent-Based Conversion Architecture

## Executive Summary

This document outlines the current implementation of the Selenium to Playwright conversion utility. The system employs a streamlined agent-based architecture where specialized components collaborate to convert a user's Selenium project (provided as a `.zip` file) into a Playwright project. 

The architecture consists of four main components:

1. **Web Application** - Provides the user interface, handles file upload/download, and coordinates the conversion workflow
2. **NATS Message Bus** - Enables asynchronous request-response communication between components
3. **Coordinator Agent** - Acts as the orchestration layer between the web app and the conversion engine
4. **MCP Conversion Server** - Performs the actual code transformation with intelligent framework detection and file conversion

This implementation prioritizes simplicity and efficiency while maintaining the core principles of the AI Marketplace platform: modularity, intelligent automation, and deterministic tool execution. The conversion process is fully automated, typically completing in 30 seconds to 2 minutes depending on project size.

---

## Table of Contents

1.  [Core Concepts](#core-concepts)
2.  [High-Level Architecture](#high-level-architecture)
3.  [Selenium-to-Playwright Architecture](#selenium-to-playwright-architecture)
4.  [Component Roles](#component-roles)
5.  [Conversion Workflow](#conversion-workflow)
6.  [Project File Structure](#project-file-structure)
7.  [How to Run the System](#how-to-run-the-system)

---

## Core Concepts

The system is built on two fundamental communication patterns:

### 1. Agent-to-Agent (A2A) Communication

-   **Definition**: Asynchronous, message-based communication between intelligent agents that can reason, plan, and make decisions.
-   **Characteristics**: Non-deterministic (LLM-powered), stateful, and suited for orchestrating complex, multi-step workflows.
-   **Usage**: Used for high-level task coordination, such as the `Playwright Converter Agent` planning the conversion process.

### 2. Model Context Protocol (MCP)

-   **Definition**: A standardized protocol for exposing deterministic, stateless tools/functions that agents can call.
-   **Characteristics**: Deterministic (same input yields same output), stateless, and synchronous (request-response).
-   **Usage**: Used for granular, function-like operations, such as the `Selenium-Playwright MCP Server` providing a tool to convert a single Selenium locator to its Playwright equivalent.

---

## High-Level Architecture

The system is built upon a message-driven architecture that enables loose coupling between components while maintaining synchronous request-response patterns where needed.

```
┌───────────────────────────────────────────────────────────────────┐
│                    🌐 Web Application                             │
│              selenium-to-playwright-app/src/index.ts              │
│                  (Express API + HTML UI)                          │
│                         Port 3000                                 │
│                                                                   │
│  • File Upload Handler (multer)                                  │
│  • ZIP Extraction & Validation                                   │
│  • NATS Request Publisher                                        │
│  • Response Handler & ZIP Generator                              │
└────────────────────────────┬──────────────────────────────────────┘
                             │
                             │ NATS Request/Response
                             │ Subject: agent.coordinator.convert
                             │ Timeout: 5 minutes
                             │ Payload: { files: [{path, content}] }
                             ↓
┌───────────────────────────────────────────────────────────────────┐
│                    📡 Message Bus (NATS)                          │
│                      nats://localhost:4222                        │
│                                                                   │
│  • Request/Response Pattern                                      │
│  • Subject-based Routing                                         │
│  • Connection Management                                         │
└────────────────────────────┬──────────────────────────────────────┘
                             │
                             │ Message Subscription
                             │ Subject: agent.coordinator.convert
                             ↓
┌───────────────────────────────────────────────────────────────────┐
│                    🤖 Coordinator Agent                           │
│              coordinator-agent/src/index.ts                       │
│                (NATS Subscriber & HTTP Client)                    │
│                                                                   │
│  • Subscribes to conversion requests                             │
│  • Forwards files to MCP server                                  │
│  • Handles API authentication                                    │
│  • Returns results to web app                                    │
└────────────────────────────┬──────────────────────────────────────┘
                             │
                             │ HTTP POST /convert
                             │ Header: Authorization: Bearer {API_KEY}
                             │ Body: { files: [{path, content}] }
                             ↓
┌───────────────────────────────────────────────────────────────────┐
│                    🧠 MCP Conversion Server                       │
│            selenium-playwright-mcp/src/index.ts                   │
│          (Framework Detection & Code Transformation)              │
│                      Port 4001                                    │
│                                                                   │
│  📋 Core Functions:                                               │
│  ├─ detectFramework()           - Identifies test framework      │
│  ├─ convertToPlaywright()       - Main conversion orchestrator   │
│  ├─ convertTestFileContent()    - Transforms test files          │
│  ├─ convertStepDefinitionContent() - Converts Cucumber steps     │
│  ├─ convertPageObjectContent()  - Transforms page objects        │
│  ├─ generatePackageJson()       - Creates package.json           │
│  ├─ generatePlaywrightConfig()  - Creates playwright.config.ts  │
│  ├─ generateTsConfig()          - Creates tsconfig.json          │
│  ├─ generateReadme()            - Creates comprehensive README   │
│  └─ generateGitignore()         - Creates .gitignore             │
│                                                                   │
│  🎯 Supported Conversions:                                        │
│  • Java/Python/JS → TypeScript                                   │
│  • Selenium WebDriver → Playwright API                           │
│  • JUnit/TestNG/Pytest → Playwright Test                        │
│  • Cucumber BDD (all languages)                                  │
└───────────────────────────────────────────────────────────────────┘
```

### Communication Flow

1. **User → Web App**: HTTP file upload via browser
2. **Web App → NATS**: Publishes conversion request on `agent.coordinator.convert` subject
3. **NATS → Coordinator**: Delivers message to subscribed coordinator agent
4. **Coordinator → MCP Server**: HTTP POST request with files and API key
5. **MCP Server → Coordinator**: Returns converted files
6. **Coordinator → NATS**: Responds with converted files
7. **NATS → Web App**: Delivers response back to waiting web app
8. **Web App → User**: HTTP file download (result.zip)

---

## Selenium-to-Playwright Architecture

The Selenium-to-Playwright conversion process is a streamlined implementation that converts a user's Selenium project (provided as a `.zip` file) into a Playwright project. The current architecture uses a simplified agent-based approach with direct MCP server integration.

![Selenium to Playwright Agent Architecture](selenium-to-playwright-diagram.png)

---

## Component Roles

-   **Web App (`app/selenium-to-playwright-app`)**
    -   **Role**: UI, API server, and workflow coordinator.
    -   **Responsibilities**:
        -   Provides a web interface for file upload at `http://localhost:3000`.
        -   Accepts the `.zip` file upload from the user.
        -   Extracts and validates the project (checks for `pom.xml`).
        -   Sends conversion request to the Coordinator Agent via NATS message bus.
        -   Receives the converted files from the Coordinator Agent.
        -   Filters out test files and backup files based on `KEEP_TESTS` environment variable.
        -   Packages the converted project as `result.zip` for download.
        -   Handles errors and provides user feedback.

-   **Message Bus (NATS)**
    -   **Role**: Central communication layer for agent coordination.
    -   **Responsibilities**:
        -   Enables request-response communication between the web app and coordinator agent.
        -   Routes messages on subject `agent.coordinator.convert`.
        -   Supports 5-minute timeout for conversion operations.
        -   Must be running on `nats://localhost:4222` (configurable via `NATS_URL` env variable).

-   **Coordinator Agent (`marketplace/agents/coordinator-agent`)**
    -   **Role**: Primary conversion orchestrator and decision-maker.
    -   **Responsibilities**:
        -   Subscribes to `agent.coordinator.convert` subject on NATS.
        -   Receives project files from the web app.
        -   Forwards files to the MCP server for conversion.
        -   Returns converted files back to the web app.
        -   Handles conversion errors and provides detailed error messages.

-   **Selenium-Playwright MCP Server (`marketplace/mcp-servers/selenium-playwright-mcp`)**
    -   **Role**: Core conversion engine with deterministic transformation logic.
    -   **Responsibilities**:
        -   Runs as HTTP server on port `4001` (configurable via `MCP_URL`).
        -   **Framework Detection**: Automatically detects project type (Cucumber BDD, TestNG, JUnit, Pytest, etc.) and language (Java, Python, C#, JavaScript, TypeScript).
        -   **File Conversion**: Converts Selenium test files to Playwright spec files:
            - Transforms Selenium WebDriver API calls to Playwright API.
            - Converts locators (By.id, By.xpath) to Playwright selectors.
            - Transforms assertions (JUnit/TestNG → Playwright expect).
            - Converts Cucumber step definitions from Java/Python to TypeScript.
        -   **Configuration Generation**: Creates complete Playwright project structure:
            - `package.json` with dependencies and test scripts.
            - `playwright.config.ts` with browser configurations.
            - `tsconfig.json` for TypeScript setup.
            - `README.md` with migration guide and usage instructions.
            - `.gitignore` for Node.js/Playwright projects.
        -   **API Endpoint**: Exposes POST `/convert` endpoint for file conversion.
        -   **Authentication**: Validates API key via Bearer token (configured via `API_KEY` env variable).

---

## Conversion Capabilities

The MCP Conversion Server provides comprehensive transformation capabilities:

### Supported Frameworks

- **Cucumber BDD** (Java, Python, JavaScript)
- **TestNG** (Java)
- **JUnit** (Java)
- **Pytest** (Python)
- **Jasmine** (JavaScript)
- **Mocha** (JavaScript)

### Supported Languages

- **Java** → TypeScript
- **Python** → TypeScript
- **C#** → TypeScript (partial)
- **JavaScript** → TypeScript
- **TypeScript** → TypeScript (modernization)

### API Transformations

The converter intelligently transforms Selenium WebDriver API calls to Playwright equivalents:

| Selenium | Playwright |
|----------|-----------|
| `WebDriver driver = new ChromeDriver()` | `const browser = await chromium.launch()` |
| `driver.get("url")` | `await page.goto("url")` |
| `driver.findElement(By.id("btn"))` | `page.locator('#btn')` |
| `driver.findElement(By.xpath("//div"))` | `page.locator('//div')` |
| `element.sendKeys("text")` | `await element.fill("text")` |
| `element.click()` | `await element.click()` |
| `element.getText()` | `await element.textContent()` |
| `Assert.assertEquals(a, b)` | `expect(a).toBe(b)` |
| `new WebDriverWait(driver, 10)` | *Auto-wait (Playwright waits automatically)* |

### Generated Project Structure

The converted Playwright project includes:

```
converted-project/
├── package.json              # Dependencies and test scripts
├── playwright.config.ts      # Browser and test configuration
├── tsconfig.json            # TypeScript compiler config
├── .gitignore               # Git ignore patterns
├── README.md                # Comprehensive usage guide
├── cucumber.js              # (Only if Cucumber detected)
├── src/
│   ├── tests/               # Converted test specs
│   │   └── *.spec.ts
│   ├── features/            # Cucumber feature files (if BDD)
│   │   └── *.feature
│   ├── step-definitions/    # Cucumber steps (if BDD)
│   │   └── *.steps.ts
│   └── pages/              # Page Object files (if detected)
│       └── *.ts
├── pom.xml.bak             # Backup of original Maven config
└── build.gradle.bak        # Backup of original Gradle config
```

### Smart Detection Features

1. **Framework Auto-Detection**: Analyzes file content and structure to identify testing framework
2. **Language Detection**: Determines source language from file extensions
3. **Pattern Recognition**: Identifies test files, step definitions, and page objects
4. **Dependency Analysis**: Extracts framework information from `pom.xml` and `build.gradle`
5. **Minimal Output**: Only generates files that exist in source project (no unnecessary scaffolding)

---

## Conversion Workflow

The following diagram illustrates the current simplified workflow from file upload to result download.

```mermaid
sequenceDiagram
    participant User
    participant WebApp as Web App (API)
    participant NATS as Message Bus
    participant Coordinator as Coordinator Agent
    participant MCP as MCP Server

    User->>WebApp: Upload Selenium project (.zip)
    WebApp->>WebApp: Extract and validate project
    WebApp->>WebApp: Filter backup files (.bak)
    WebApp->>NATS: Publish request on 'agent.coordinator.convert'
    
    NATS->>Coordinator: Deliver conversion request
    Coordinator->>Coordinator: Receive project files
    
    Coordinator->>MCP: POST /convert (with files + API key)
    
    MCP->>MCP: Detect framework (Cucumber, TestNG, JUnit, etc.)
    MCP->>MCP: Convert test files (Java/Python → TypeScript)
    MCP->>MCP: Convert step definitions (if Cucumber)
    MCP->>MCP: Convert page objects (if detected)
    MCP->>MCP: Generate config files (playwright.config.ts, package.json, etc.)
    MCP->>MCP: Organize files into proper structure
    
    MCP-->>Coordinator: Return converted files
    
    Coordinator->>NATS: Respond with converted files
    NATS-->>WebApp: Deliver conversion response
    
    WebApp->>WebApp: Filter test files (based on KEEP_TESTS)
    WebApp->>WebApp: Package files as result.zip
    WebApp->>User: Download result.zip
```

### Conversion Process Details

1. **Upload & Validation**
   - User uploads Selenium project as `.zip` file via web interface
   - Web app extracts files and validates presence of `pom.xml`
   - Backup files (`.bak`) are filtered out before sending to agent

2. **Agent Coordination**
   - Web app publishes conversion request to NATS subject `agent.coordinator.convert`
   - Request includes array of files with `path` and `content` properties
   - 5-minute timeout for conversion operation

3. **Framework Detection & Conversion**
   - MCP server analyzes project files to detect:
     - Testing framework (Cucumber BDD, TestNG, JUnit, Pytest, Jasmine, Mocha)
     - Programming language (Java, Python, C#, JavaScript, TypeScript)
     - Project features (Selenium, Cucumber, test annotations)
   - Performs intelligent conversions based on detected framework

4. **File Transformations**
   - **Feature Files** (`.feature`): Copied as-is to `src/features/`
   - **Step Definitions**: Converted from Java/Python to TypeScript (`src/step-definitions/*.steps.ts`)
   - **Test Files**: Converted to Playwright specs (`src/tests/*.spec.ts`)
   - **Page Objects**: Converted to TypeScript pages (`src/pages/*.ts`)
   - **Config Files**: Original `pom.xml`/`build.gradle` backed up as `.bak`

5. **Configuration Generation**
   - Creates complete Node.js/TypeScript project structure
   - Generates all necessary config files for Playwright
   - Includes comprehensive README with migration guide

6. **Output Filtering & Packaging**
   - Web app filters output based on `KEEP_TESTS` environment variable:
     - If `false` (default): Excludes `src/tests/` folder and `.spec.ts` files
     - If `true`: Includes all generated files
   - Always excludes `.bak` backup files from download
   - Packages remaining files as `result.zip`

7. **Download**
   - User receives `result.zip` with converted Playwright project
   - Ready to extract, run `npm install`, and execute tests

---

## Project File Structure

The project is organized as a pnpm monorepo. All commands should be run from the root `ai-marketplace/` directory.

```
ai-marketplace/
├── .env                                      # Environment configuration (API_KEY, NATS_URL, etc.)
├── .env-example                              # Example environment file
├── package.json                              # Root package with workspace scripts
├── pnpm-workspace.yaml                       # Workspace configuration
├── turbo.json                               # Build orchestration
├── tsconfig.json                            # Root TypeScript config
├── README.md                                # Project documentation
├── SELENIUM_TO_PLAYWRIGHT_ARCHITECTURE.md   # This document
├── ARCHITECTURE_OVERVIEW.md                 # Platform architecture overview
├── app/
│   └── selenium-to-playwright-app/          # 🌐 Web Application (Port 3000)
│       ├── src/
│       │   └── index.ts                    # Express API, HTML UI, file upload/download
│       ├── uploads/                        # Temporary upload directory (auto-cleaned)
│       ├── package.json                    # Dependencies: express, multer, nats, etc.
│       └── tsconfig.json
├── marketplace/
│   ├── agents/
│   │   └── coordinator-agent/              # 🤖 Coordinator Agent (Active)
│   │       ├── src/
│   │       │   └── index.ts               # NATS subscriber, MCP HTTP client
│   │       ├── package.json               # Dependencies: nats, node-fetch, dotenv
│   │       └── tsconfig.json
│   └── mcp-servers/
│       └── selenium-playwright-mcp/        # 🧠 MCP Conversion Server (Port 4001)
│           �├── src/
│           │   └── index.ts               # Framework detection & code transformation
│           │   # - detectFramework()
│           │   # - convertToPlaywright()
│           │   # - generatePackageJson()
│           │   # - generatePlaywrightConfig()
│           │   # - convertTestFileContent()
│           │   # - convertStepDefinitionContent()
│           ├── package.json               # Dependencies: express, cors, dotenv
│           └── tsconfig.json
├── platform/                                # Platform utilities (shared)
│   ├── message-bus/                        # NATS client wrapper
│   ├── registry/                           # Agent registry (future use)
│   └── sdk/                                # SDK for building agents
└── examples/                                # Example files and demos
```

### Active Components

Currently, the system uses these active components for Selenium to Playwright conversion:

1. **selenium-to-playwright-app** (`app/selenium-to-playwright-app/src/index.ts`)
   - Web UI and API server
   - File upload/download handling
   - NATS message publisher
   - ZIP packaging and filtering
   - Runs on port 3000

2. **coordinator-agent** (`marketplace/agents/coordinator-agent/src/index.ts`)
   - Message bus subscriber
   - HTTP client to MCP server
   - Request/response forwarder
   - API authentication handler
   - Bridges NATS and HTTP protocols

3. **selenium-playwright-mcp** (`marketplace/mcp-servers/selenium-playwright-mcp/src/index.ts`)
   - Core conversion engine (~760 lines)
   - Framework detection logic
   - Code transformation functions
   - Configuration file generators
   - Runs on port 4001

---

## How to Run the System

The system requires multiple services to be running. You can start all services at once or run them individually for development/debugging.

### Prerequisites

Before running the system, ensure you have:

1. **Node.js 20+** and **pnpm 10.24.0+** installed
2. **NATS server** installed and accessible
3. **Environment variables** configured in `.env` file at the root:
   ```env
   API_KEY=your-secret-api-key-here
   MCP_URL=http://localhost:4001
   NATS_URL=nats://localhost:4222
   KEEP_TESTS=false  # Set to true to include test files in output
   ```

### Option 1: Run All Services (Recommended)

From the `ai-marketplace` root directory, run:

```bash
pnpm start:full-system
```

This single command starts all required services concurrently:
- Web API (port 3000)
- Coordinator Agent (NATS subscriber)
- MCP Conversion Server (port 4001)

**Note**: You must start NATS server separately before running this command.

### Option 2: Run Services Individually

If you need to run services separately (for debugging or development), open a terminal for each and run from the `ai-marketplace` root directory:

1.  **NATS Message Bus** (Required First)
    ```bash
    nats-server
    ```
    - Should start on default port `4222`
    - Must be running before starting other services
    - Keep this terminal open

2.  **MCP Conversion Server** (Required)
    ```bash
    pnpm start:mcp
    ```
    - Starts on port `4001`
    - Provides the core conversion logic
    - Requires `API_KEY` in `.env` file

3.  **Coordinator Agent** (Required)
    ```bash
    pnpm start:coordinator
    ```
    - Subscribes to NATS subject `agent.coordinator.convert`
    - Bridges web app and MCP server
    - Requires NATS to be running

4.  **Web Application** (Required)
    ```bash
    pnpm start:api
    ```
    - Starts on port `3000`
    - Provides web UI at `http://localhost:3000`
    - Requires NATS and Coordinator Agent to be running

### Verifying Services

Check that all services are running correctly:

1. **NATS**: Should show "Server is ready" in terminal
2. **MCP Server**: Visit `http://localhost:4001` - should show "🧠 Selenium → Playwright MCP Server running"
3. **Coordinator Agent**: Should show "Subscribed to agent.coordinator.convert" in terminal
4. **Web App**: Visit `http://localhost:3000` - should show upload interface

### How to Perform a Conversion

1.  Open your browser and navigate to **`http://localhost:3000`**
2.  Prepare your Selenium project as a `.zip` file containing:
    - `pom.xml` (required for validation)
    - Selenium test files (`.java`, `.py`, etc.)
    - Optional: Cucumber feature files (`.feature`)
    - Optional: Step definitions
    - Optional: Page Object files
3.  Click **"Select ZIP"** button and choose your `.zip` file
4.  Click **"Upload & Convert"**
5.  Wait for the conversion (progress bar will show activity)
6.  After processing (typically 30 seconds to 2 minutes), `result.zip` will automatically download
7.  Extract `result.zip` to see your converted Playwright project

### Post-Conversion Steps

After downloading `result.zip`:

1. Extract the archive to a new directory:
   ```bash
   unzip result.zip -d my-playwright-project
   cd my-playwright-project
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Install Playwright browsers:
   ```bash
   npx playwright install
   ```

4. Run tests:
   ```bash
   npm test                  # Run all tests
   npm run test:headed       # Run with visible browser
   npm run test:ui           # Interactive UI mode
   npm run test:debug        # Debug mode
   ```

5. Review the generated `README.md` in the converted project for detailed usage instructions

### Troubleshooting

**Problem**: "NATS server not reachable"
- **Solution**: Start NATS server first using `nats-server` command

**Problem**: "Conversion failed - Missing or invalid Authorization header"
- **Solution**: Ensure `API_KEY` is set in your `.env` file

**Problem**: "No pom.xml file found in the zip archive"
- **Solution**: Ensure your Selenium project includes a `pom.xml` file at the root

**Problem**: Web app shows "Message bus (NATS) is not connected"
- **Solution**: 
  1. Verify NATS is running on port 4222
  2. Check `NATS_URL` in `.env` file
  3. Restart the web app

**Problem**: Download produces empty or incomplete ZIP
- **Solution**:
  1. Check MCP server logs for conversion errors
  2. Verify your Selenium project structure
  3. Check if `KEEP_TESTS` environment variable is set correctly

**Problem**: Services won't start
- **Solution**:
  ```bash
  # Clean and rebuild
  pnpm install
  pnpm build
  ```

### Environment Variables Reference

| Variable | Description | Default | Required |
|----------|-------------|---------|----------|
| `API_KEY` | Authentication key for MCP server | - | Yes |
| `MCP_URL` | MCP server endpoint | `http://localhost:4001` | No |
| `NATS_URL` | NATS message bus URL | `nats://localhost:4222` | No |
| `KEEP_TESTS` | Include test files in output | `false` | No |

### Available Scripts

All commands should be run from the `ai-marketplace` root directory:

| Script | Description |
|--------|-------------|
| `pnpm build` | Build all packages in the monorepo |
| `pnpm start:full-system` | Start all services (API, Coordinator, MCP) |
| `pnpm start:api` | Start web app only |
| `pnpm start:coordinator` | Start coordinator agent only |
| `pnpm start:mcp` | Start MCP server only |