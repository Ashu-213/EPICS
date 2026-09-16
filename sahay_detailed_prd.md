# Product Requirements Document (PRD)
## Project: Sahay — Predictive Disaster Intelligence & Rapid Emergency Response Platform

---

### Document Information
- **Document Version:** 1.0.0
- **Product Name:** Sahay (सहाय)
- **Academic Context:** DSN3099 — Engineering Projects in Community Service (EPICS), VIT Bhopal University
- **Repository:** `DSN3099` (v1.0 overhaul)
- **Document Status:** Complete / Baseline Architecture

---

## 1. Executive Summary & Vision

### 1.1 Product Vision
**Sahay** is an integrated disaster intelligence and emergency preparedness web platform designed to bridge the gap between predictive hydrological analytics and on-the-ground citizen disaster response. 

During natural crises such as sudden river surges, flash floods, or erratic monsoon downpours, citizens and local administrative volunteers frequently lack access to centralized, easy-to-understand predictive data and rapid emergency utilities. Sahay provides:
1. **Predictive Hydrological Intelligence:** Machine Learning models forecasting water discharge and classifying flood risk for major river basins, alongside subdivision-level monsoon rainfall forecasting.
2. **Citizen Life-Support Hub:** Zero-latency blood bank geolocation directory, categorized national emergency helplines, interactive disaster Standard Operating Procedures (SOPs), and an incident-reporting dispatch simulator.
3. **High-Impact Glassmorphic UX:** Modern, responsive dark-mode interface built to convey urgent information clearly without sensory overload.

### 1.2 Target Audience & Stakeholders
| Stakeholder Group | Needs & Expectations | Primary Touchpoints |
| :--- | :--- | :--- |
| **Citizens in Vulnerable Basins** | Early risk warnings, emergency contacts, actionable survival checklists. | Flood Forecasting, SOP Guidelines, Emergency Helplines |
| **Relief Volunteers & NGOs** | Blood availability locating, contact directories, incident escalation simulation. | Blood Assistance Portal, Incident Dispatch Simulator |
| **Academic & Hydrology Researchers** | Model comparison (1D-CNN vs Random Forest), river runoff metrics, historical vs predicted validation. | Hydrology & Meteorology Prediction Engines |
| **Emergency First Responders (NDRF/Civil Defense)** | Rapid triage info, coordinates, severity levels. | Incident Reporting Module (Prototype simulation) |

---

## 2. Functional Requirements

### 2.1 Hydrology & Flood Risk Forecasting
- **FR-FL-01 (River Basin Selection):** System shall support 5 major river basins with verified hydrological historical datasets:
  - Cauvery Basin
  - Godavari Basin
  - Krishna Basin
  - Mahanadi Basin
  - Son Basin
- **FR-FL-02 (Date Input & Horizon Identification):** System shall accept user-specified query dates and differentiate between:
  - *Historical Dates:* Within the bounds of recorded dataset. System fetches historical sensor metrics, evaluates LDA classifier performance against ground truth, and returns computed Mean Absolute Error (MAE).
  - *Future Dates:* Past the latest recorded dataset timestamp. System dynamically invokes the time-series forecasting engine (`ARIMA`).
- **FR-FL-03 (Time-Series Extrapolation - ARIMA):** System shall train an `ARIMA(p=5, d=1, q=0)` model with daily/weekly resampling to extrapolate:
  - River Discharge ($m^3/s$)
  - Flood Runoff
  - Daily Runoff
  - Weekly Runoff (expanded across daily horizons)
- **FR-FL-04 (Risk Classification - LDA):** Extrapolated/historical runoff vectors shall be processed through a trained `LinearDiscriminantAnalysis` classifier (balanced using `SMOTE` over-sampling) to assign a discrete risk class:
  - `Normal` (Class 0: No immediate riverbank breach risk)
  - `High` (Class 1: Alert threshold exceeded, high potential for localized inundation)
- **FR-FL-05 (Dynamic Chart Rendering):** System shall generate a dark-themed, 30-day temporal window chart (`app/static/charts/flood.png`) displaying:
  - Discharge trend curve (historical blue `#3b82f6` or forecasted purple `#a78bfa`)
  - Red vertical marker line with exact value tooltip for the selected query date
  - Formatted axes, dark backdrop (`#0d1424`), and high DPI clarity

---

### 2.2 Meteorology & Rainfall Analysis
- **FR-RF-01 (Subdivision Selection):** System shall provide coverage for all 36 Indian Meteorological Subdivisions (e.g., East Madhya Pradesh, Coastal Karnataka, Tamil Nadu, etc.) based on IMD 1901–2021 records.
- **FR-RF-02 (Dual Forecasting Engines):** Users shall select between two distinct algorithmic engines:
  1. **1D Convolutional Neural Network (Deep Learning):**
     - Architecture: 3-month lookback window `(3, 1)` $\rightarrow$ Conv1D(64) $\rightarrow$ Conv1D(128) $\rightarrow$ Flatten $\rightarrow$ Dense(128) $\rightarrow$ Dropout(0.2) $\rightarrow$ Dense(64) $\rightarrow$ Dense(32) $\rightarrow$ Dense(1, linear).
     - Optimizer: `Adamax`, Loss: `MSE`.
     - Model Persistence: Cached in `app/trained/rainfall_cnn_<subdivision>.h5` to prevent redundant 20-epoch retraining.
  2. **Random Forest Regressor (Ensemble ML):**
     - 100 Decision Trees (`n_estimators=100`, `random_state=42`).
     - Fast on-the-fly execution and robust variance tracking.
- **FR-RF-03 (Metric Computation):** System shall predict rainfall for 9 consecutive months (April through December) and calculate:
  - **Mean Absolute Error (MAE):** Deviation in millimeters ($mm$).
  - **Explained Variance Score:** Statistical goodness of fit against observed data.
- **FR-RF-04 (Comparative Visualization):** System shall generate a high-contrast side-by-side bar chart (`app/static/charts/rainfall.png`) contrasting Ground Truth ($mm$) vs Model Prediction ($mm$) with value labels above bars.

---

### 2.3 Blood Bank Directory & Donor Assistance
- **FR-BL-01 (Dataset In-Memory Cache):** System shall ingest `blood-banks-india.csv` (e-RaktKosh / Open Government Data) at application boot, normalizing Unicode and whitespace.
- **FR-BL-02 (Cascading Dynamic AJAX Filtering):**
  - `/getStates`: Returns unique sorted states list.
  - `/getCities?state=<state>`: Returns cities dynamically filtered by chosen state without full page reload.
  - `/searchBloodBanks`: POST endpoint returning verified matching blood banks with name, address, city, state, and contact phone numbers.
- **FR-BL-03 (Actionable Result Cards):** UI shall provide:
  - Click-to-dial `tel:` links for immediate dispatch during an emergency.
  - One-click "Copy Address" utility.
  - Direct Google Maps routing query link.
- **FR-BL-04 (Donor Eligibility Pre-Screening):** Interactive screening tool verifying:
  - Age (18–65 years)
  - Weight ($\ge 45\text{ kg}$)
  - Hemoglobin ($\ge 12.5\text{ g/dL}$)
  - Cooldown checks (tattoos, major surgeries, recent viral infection).

---

### 2.4 Interactive Standard Operating Procedures (SOPs)
- **FR-SOP-01 (Disaster Categorization):** Detailed emergency protocols for 7 major natural perils:
  - Floods & Flash Inundations
  - Earthquakes & Seismic Activity
  - Cyclones & Severe Storm Surges
  - Landslides & Mudflows
  - Tsunamis & Coastal Warnings
  - Wildfires & Forest Fires
  - Severe Thunderstorms & Lightning
- **FR-SOP-02 (Phase-Segregated Guidance):** Each disaster category structured into 3 distinct phases:
  - **Phase 1: Before (Mitigation & Preparation):** Structural checks, survival kit assembly, evacuation route mapping.
  - **Phase 2: During (Active Survival Actions):** "Drop, Cover, Hold", elevated ground protocols, gas/power shutoff rules.
  - **Phase 3: After (Recovery & Safety Protocol):** Avoiding contaminated water, electrical inspection, reporting hazards.
- **FR-SOP-03 (Interactive Checklist):** Browser local storage/session-backed interactive checkboxes for emergency backpack essentials (torch, water purification tablets, first-aid kit, battery radio).

---

### 2.5 Quick-Dial Emergency Helplines
- **FR-EC-01 (National Helplines):** Instant-access cards for:
  - National Emergency Number: `112`
  - Police: `100`
  - Fire Services: `101`
  - Ambulance / EMS: `102` / `108`
  - NDRF / Disaster Management: `1078` / `011-24363260`
  - Women Helpline: `1091` / `181`
  - Childline: `1098`
- **FR-EC-02 (State Emergency Operations Centers - SEOC):** Searchable list of state-level disaster management authority telephone desks.

---

### 2.6 Incident Reporting Simulator (Citizen Dispatch Prototype)
- **FR-IR-01 (Disaster Type & Severity Input):** Hazard selection (Flood, Wildfire, Landslide, Structural Collapse, Road Blockage, Hazardous Spill).
- **FR-IR-02 (Geolocation Capture):** Browser HTML5 Geolocation API integration to detect user latitude and longitude with fallback manual landmark entry.
- **FR-IR-03 (Simulation Workflow):**
  - Form validation $\rightarrow$ Progress spinner $\rightarrow$ Mock Dispatch Ticket Generation.
  - Simulated timeline steps: `Ticket Created` $\rightarrow$ `Triaged by Regional Control` $\rightarrow$ `Unit Assigned (NDRF Team 4)` $\rightarrow$ `Dispatched`.
  - Prominent disclaimer banner indicating prototype status to prevent misuse.

---

## 3. System Architecture & End-to-End Flow

### 3.1 High-Level Architecture Diagram
```mermaid
flowchart TD
    subgraph ClientLayer ["Client Presentation Layer (Browser)"]
        UI["Dark Glassmorphic UI (HTML5, Jinja2, Vanilla CSS3)"]
        JS["Client Interactivity (Vanilla JS, AJAX Fetch API)"]
        AudioVisual["Dynamic Charts (.png) & SVG Visuals"]
    end

    subgraph AppServer ["Application Backend (Flask WSGI Server)"]
        Router["routes.py (Blueprint Router & Controllers)"]
        Init["app/__init__.py (App Factory & Config)"]
        MemCache["In-Memory Cache (df_blood, Model References)"]
    end

    subgraph CoreEngines ["Machine Learning & Analytical Engines"]
        HydroCore["hydrology.py\n- ARIMA Time-series\n- SMOTE Re-balancer\n- LDA Classifier"]
        RainCore["rainfall.py\n- 1D-CNN (Keras/TensorFlow)\n- Random Forest (Scikit-Learn)\n- Matplotlib Agg Chart Engine"]
    end

    subgraph DataStorage ["Data & Artifact Storage Layer"]
        RiverData["app/data/hydrology/\n(Cauvery, Godavari, Krishna, Mahanadi, Son .xlsx)"]
        IMDData["app/data/meteorology/\n(imd-rainfall-2021.csv)"]
        BloodData["app/data/healthcare/\n(blood-banks-india.csv)"]
        TrainedModels["app/trained/\n(.h5 CNN models & .pkl artifacts)"]
        RenderedCharts["app/static/charts/\n(flood.png, rainfall.png)"]
    end

    UI -->|HTTP Requests / Form Submissions| Router
    JS -->|Async Fetch API| Router
    Router --> MemCache
    Router --> HydroCore
    Router --> RainCore

    HydroCore --> RiverData
    HydroCore --> RenderedCharts
    RainCore --> IMDData
    RainCore --> TrainedModels
    RainCore --> RenderedCharts

    MemCache --> BloodData
    RenderedCharts --> AudioVisual
    Router -->|Rendered Templates| UI
```

---

### 3.2 Detailed Module Sequence Flows

#### 3.2.1 Flood Forecasting & Classification Sequence
```mermaid
sequenceDiagram
    autonumber
    actor User as Citizen / Researcher
    participant Web as Web Interface (floodForm.html)
    participant Route as Flask Router (/floodResults)
    participant Hydro as Hydrology Engine (hydrology.py)
    participant ARIMA as ARIMA Model (statsmodels)
    participant LDA as LDA Classifier (scikit-learn)
    participant Plotter as Matplotlib (Agg Engine)
    participant View as Output View (floodResults.html)

    User->>Web: Select River (e.g. Godavari) & Target Date
    Web->>Route: POST Form Data [River, Date]
    Route->>Hydro: drive(river, date)
    Hydro->>Hydro: Load Godavari.xlsx & check if Date > max(dataset)

    alt Date is Historical
        Hydro->>LDA: Pass historical 4-feature vector
        LDA-->>Hydro: Output: Predicted Risk (Normal/High) & MAE
    else Date is Future
        Hydro->>ARIMA: Fit ARIMA(5,1,0) on Discharge & Runoff
        ARIMA-->>Hydro: Forecasted Daily/Weekly Runoff Metrics
        Hydro->>LDA: Predict Risk Class on Forecasted Vector
        LDA-->>Hydro: Output: Predicted Risk (Normal/High)
    end

    Hydro->>Plotter: plot_flood_graph(30-day window centered on date)
    Plotter->>Plotter: Render & Save app/static/charts/flood.png
    Hydro-->>Route: Return {discharge, runoff metrics, risk, mae}
    Route->>View: Render floodResults.html with metrics & updated chart
    View-->>User: Display Risk Assessment, Gauge Cards & Discharge Curve
```

#### 3.2.2 Rainfall Analysis Engine Flow
```mermaid
sequenceDiagram
    autonumber
    actor User as User
    participant Web as rainfallForm.html
    participant Route as Flask Router (/rainfallResults)
    participant Rain as Rainfall Core (rainfall.py)
    participant CNN as 1D-CNN (TensorFlow/Keras)
    participant RF as Random Forest (Scikit-Learn)
    participant Plotter as Matplotlib Bar Chart
    participant View as rainfallResults.html

    User->>Web: Select Region, Year, and Model Type (CNN or RF)
    Web->>Route: POST Form [Region, Year, model_type]
    Route->>Rain: predict_rainfall(year, region, model_type)
    Rain->>Rain: Load imd-rainfall-2021.csv & generate 3-month lookback sequences

    alt Model Selected: CNN
        alt Model Cached in app/trained/
            Rain->>CNN: load_model(rainfall_cnn_<region>.h5)
        else Model Missing
            Rain->>CNN: Construct Conv1D Architecture & Train 20 Epochs
            CNN->>Rain: Save model to app/trained/
        end
        Rain->>CNN: model.predict(xTesting)
    else Model Selected: Random Forest
        Rain->>RF: Train RandomForestRegressor(n_estimators=100) on Region data
        Rain->>RF: model.predict(xTesting)
    end

    Rain->>Plotter: plot_rainfall_graph(groundtruth, prediction, title)
    Plotter->>Plotter: Save app/static/charts/rainfall.png
    Rain-->>Route: Return MAE (mm) & Explained Variance Score
    Route->>View: Render rainfallResults.html
    View-->>User: Display Metrics, Accuracy Score & Grouped Bar Chart
```

#### 3.2.3 Blood Bank Geolocation Flow
```mermaid
sequenceDiagram
    autonumber
    actor User as Emergency User
    participant Web as bloodPortal.html
    participant Route as Flask Endpoints
    participant Cache as In-Memory df_blood

    Note over Route,Cache: On Server Boot: Load blood-banks-india.csv & TitleCase columns
    User->>Web: Open Blood Portal Page
    Web->>Route: GET /getStates
    Route->>Cache: Extract sorted unique states
    Cache-->>Route: List of 36 States/UTs
    Route-->>Web: JSON Array of States
    Web->>Web: Populate State Dropdown

    User->>Web: Selects State (e.g., "Karnataka")
    Web->>Route: GET /getCities?state=Karnataka
    Route->>Cache: Filter df_blood by normalized state
    Cache-->>Route: Unique Cities list
    Route-->>Web: JSON Array of Cities
    Web->>Web: Populate City Dropdown

    User->>Web: Selects City & Clicks "Find Blood Banks"
    Web->>Route: POST /searchBloodBanks [state, city]
    Route->>Cache: Query exact / fuzzy city match
    Cache-->>Route: Matching blood bank records (Name, Address, Phone)
    Route-->>Web: JSON [ {Name, Address, Contact, State, City}, ... ]
    Web->>Web: Render responsive glass cards with click-to-call & copy address
```

---

## 4. Complete Repository Folder Structure

```text
DSN3099/
│
├── .env.example                     # Sample configuration for environment variables (SECRET_KEY, FLASK_DEBUG)
├── .gitignore                       # Git ignore rules for virtual environments, Python caches, and temporary files
├── LICENSE                          # MIT Open-Source License (with explicit exclusions for third-party datasets)
├── README.md                        # Master comprehensive repository documentation and specifications
├── requirements.txt                 # Exact pinned dependencies (Flask, TensorFlow, Scikit-Learn, Statsmodels, etc.)
├── run.py                           # Local WSGI development server entry point (app.run(debug=True))
│
├── app/                             # Active Application Package (v2.0 Architecture)
│   ├── __init__.py                  # Application Factory: Flask initialization, blueprint registration, error handlers
│   ├── routes.py                    # Master HTTP Route definitions, form controllers, and RESTful AJAX endpoints
│   │
│   ├── core/                        # Isolated Machine Learning & Analytical Pipelines
│   │   ├── __init__.py              # Package marker
│   │   ├── hydrology.py             # Flood prediction: ARIMA time-series forecaster, SMOTE, LDA risk classifier, chart plotter
│   │   └── rainfall.py              # Rainfall analysis: 1D-CNN deep learning pipeline, Random Forest regressor, grouped bar plotter
│   │
│   ├── data/                        # Curated Datasets for Offline & Online Inference
│   │   ├── healthcare/              # Health & Emergency Directories
│   │   │   └── blood-banks-india.csv# National Blood Bank database (e-RaktKosh / data.gov.in)
│   │   ├── hydrology/               # Historical Hydrological River Basin Workbooks
│   │   │   ├── Cauvery.xlsx         # CWC water discharge & runoff metrics (Cauvery basin)
│   │   │   ├── Godavari.xlsx        # CWC water discharge & runoff metrics (Godavari basin)
│   │   │   ├── Krishna.xlsx         # CWC water discharge & runoff metrics (Krishna basin)
│   │   │   ├── Mahanadi.xlsx        # CWC water discharge & runoff metrics (Mahanadi basin)
│   │   │   └── Son.xlsx             # CWC water discharge & runoff metrics (Son basin)
│   │   └── meteorology/             # Historical Weather & Precipitation Records
│   │       └── imd-rainfall-2021.csv# IMD subdivision-wise monthly rainfall (1901–2021)
│   │
│   ├── static/                      # Static Web Assets
│   │   ├── charts/                  # Server-Rendered Visualization Output Directory
│   │   │   ├── flood.png            # Dynamically generated 30-day flood discharge curve
│   │   │   └── rainfall.png         # Dynamically generated ground truth vs prediction bar chart
│   │   ├── css/                     # Stylesheet Architecture
│   │   │   ├── sahay.css            # Unified glassmorphic design system tokens, components, and animations
│   │   │   └── rainfallPrediction.css# Auxiliary styles for legacy meteorology views
│   │   └── images/                  # Visual Assets & Branding
│   │       ├── logo.svg             # Vector brand icon for Sahay
│   │       ├── sahay-preview.png    # High-resolution social media / hero banner image
│   │       └── ...                  # Icons and hazard visual elements
│   │
│   ├── templates/                   # Jinja2 Modular HTML Views
│   │   ├── base.html                # Base layout skeleton (navigation, animated backdrop, footer, notifications)
│   │   ├── index.html               # Main landing page (hero banner, feature cards, live quick-stats)
│   │   ├── 404.html                 # Custom glassmorphic 404 error page
│   │   ├── about.html               # About project, academic EPICS origins, team roster, tech architecture overview
│   │   ├── floodForm.html           # Hydrology input form (river dropdown, date selector, explanation guide)
│   │   ├── floodResults.html        # Flood output dashboard (risk badge, gauge cards, dynamic chart display)
│   │   ├── rainfallForm.html        # Rainfall input form (subdivision picker, year selector, CNN vs RF toggle)
│   │   ├── rainfallResults.html     # Rainfall output dashboard (MAE metric, variance score, comparative chart)
│   │   ├── bloodPortal.html         # Blood assistance portal (donor quiz, cascading state/city search, result cards)
│   │   ├── emergencyContacts.html   # National emergency directory, quick dialers, state authority numbers
│   │   ├── sopGuidelines.html       # Interactive tabbed disaster checklists (7 Perils x 3 Phases)
│   │   └── reportIncident.html      # Incident reporting simulation (interactive hazard triage and mock dispatch)
│   │
│   └── trained/                     # Serialized Model Binaries & Weight Checkpoints
│       ├── Cauvery_LDA.pkl          # Serialized LDA classifier for Cauvery basin
│       ├── Godavari_LDA.pkl         # Serialized LDA classifier for Godavari basin
│       ├── Krishna_LDA.pkl          # Serialized LDA classifier for Krishna basin
│       ├── Mahanadi_LDA.pkl         # Serialized LDA classifier for Mahanadi basin
│       ├── Son_LDA.pkl              # Serialized LDA classifier for Son basin
│       ├── rainfall_cnn_*.h5        # Pre-trained Keras HDF5 models for meteorology subdivisions
│       └── ...                      # Prophet & auxiliary baseline weights
│
├── screenshots/                     # High-Resolution UI Dashboards & Screenshots (organized module-wise)
│   ├── 1-homepage/                  # Landing page hero, feature grid, footer
│   ├── 2-flood-forecasting/         # Flood inputs, processing states, output charts, metrics
│   ├── 3-rainfall-analysis/         # Rainfall selectors, CNN & RF chart outputs
│   ├── 4-blood-locator/             # Eligibility test, cascading search, results
│   ├── 5-disaster-sops/             # Tabbed disaster guides and checklists
│   ├── 6-emergency-contacts/        # Direct-dial emergency cards
│   ├── 7-incident-reporting/        # Mock incident dispatch workflow
│   ├── 8-about/                     # System architecture, team credits, EPICS info
│   └── 9-error/                     # Error handling views
│
└── v0Archive/                       # Archived Legacy Prototype (EPICS 2025 Initial Concept)
    ├── docs/                        # Legacy project documentation, final reports, and demonstration media
    ├── hyperspaceTemplate/          # Legacy HTML/CSS template assets
    └── ...                          # Original scratch scripts and initial prototypes
```

---

## 5. API Specification & Interface Contracts

### 5.1 Hydrological Endpoints
#### `GET /floodForecasting`
- **Description:** Renders the river basin and target date selection interface.
- **Response:** HTML (`floodForm.html`).

#### `POST /floodResults`
- **Description:** Executes hydrology pipeline and displays prediction dashboard.
- **Request Parameters (Form Encoded):**
  - `SEL`: Name of river basin (`cauvery`, `godavari`, `krishna`, `mahanadi`, `son`).
  - `DATE`: Target date in `YYYY-MM-DD` format.
- **Response:** HTML (`floodResults.html`) containing:
  - Discharge ($m^3/s$)
  - Flood Runoff
  - Daily Runoff
  - Weekly Runoff
  - Mean Absolute Error (`MAE` or `'NIL'`)
  - Predicted Status (`'Normal'` or `'High'`)
  - Actual Flood Status (`'Normal'`, `'High'`, or `'NIL'`)

---

### 5.2 Meteorology Endpoints
#### `GET /rainfallAnalysis`
- **Description:** Renders the rainfall forecasting configuration interface.
- **Response:** HTML (`rainfallForm.html`).

#### `POST /rainfallResults`
- **Description:** Runs 1D-CNN or Random Forest forecasting and displays comparative metrics.
- **Request Parameters (Form Encoded):**
  - `SEL`: Name of the meteorological subdivision (e.g., `Tamil Nadu`, `Kerala`).
  - `Year`: Integer year string (e.g., `2015`).
  - `model_type`: Model selector (`'CNN'` or `'RF'`).
- **Response:** HTML (`rainfallResults.html`) containing MAE, Explained Variance Score, and embedded bar chart.

---

### 5.3 Blood Bank Geolocation Endpoints
#### `GET /getStates`
- **Description:** Returns all unique states and union territories present in the database.
- **Response:** JSON Array of strings:
  ```json
  ["Andhra Pradesh", "Assam", "Bihar", "Delhi", "Karnataka", "Maharashtra", "Tamil Nadu", "..."]
  ```

#### `GET /getCities?state=<state_name>`
- **Description:** Returns cities within a specified state.
- **Query Parameter:** `state` (String)
- **Response:** JSON Array of city strings (capped at 200 sorted entries):
  ```json
  ["Bengaluru", "Mangaluru", "Mysuru", "Hubballi", "..."]
  ```

#### `POST /searchBloodBanks`
- **Description:** Searches for blood banks by state and city.
- **Request Parameters (Form Encoded):**
  - `state`: State name.
  - `city`: City/Town name.
- **Success Response (200 OK):**
  ```json
  [
    {
      "State": "Karnataka",
      "City": "Bengaluru",
      "Name": "Rashtrotthana Blood Centre",
      "Address": "Kempegowda Nagar, Bengaluru - 560019",
      "Contact": "080-26612345"
    }
  ]
  ```
- **Fuzzy Fallback Response (404 Not Found):**
  ```json
  {
    "error": "No city named 'Banglore' found in state 'Karnataka'.",
    "suggestions": ["Bengaluru", "Belagavi", "Ballari"]
  }
  ```

---

## 6. Comprehensive Dataset Specifications & Data Dictionary

Sahay's predictive models and geolocation services rely on verified public and governmental datasets spanning hydrology, meteorology, and emergency healthcare infrastructure.

```mermaid
flowchart LR
    subgraph RawData ["Government & Open Data Sources"]
        CWC["Central Water Commission (CWC)\n& India-WRIS"]
        IMD["Indian Meteorological Dept (IMD)\n& data.gov.in"]
        MOHFW["MoHFW / e-RaktKosh\n& OGD Platform"]
    end

    subgraph ProjectStorage ["app/data/ Directory"]
        HydroFiles["hydrology/*.xlsx\n(Cauvery, Godavari, Krishna, Mahanadi, Son)"]
        RainFiles["meteorology/imd-rainfall-2021.csv\n(1901-2021 Subdivisions)"]
        BloodFiles["healthcare/blood-banks-india.csv\n(3,380+ National Facilities)"]
    end

    subgraph Pipelines ["Target Pipelines & Usages"]
        P1["ARIMA Trend Forecaster\n& LDA Risk Classifier"]
        P2["1D-CNN Lookback Model\n& Random Forest Regressor"]
        P3["In-Memory Pandas Cache\n& Dynamic AJAX Locators"]
    end

    CWC --> HydroFiles --> P1
    IMD --> RainFiles --> P2
    MOHFW --> BloodFiles --> P3
```

---

### 6.1 Hydrological River Basin Datasets
- **Directory Path:** `app/data/hydrology/`
- **Source Authority:** Central Water Commission (CWC), Ministry of Jal Shakti, Government of India & India-WRIS (Water Resources Information System).
- **Format:** Microsoft Excel (`.xlsx`), multi-decade historical daily gauging records.
- **Coverage & Basins:**
  | Basin Dataset | Approximate File Size | Gauging Scope | River System Profile |
  | :--- | :--- | :--- | :--- |
  | `Cauvery.xlsx` | 345 KB | 1965 – 2018 | Southern Peninsular basin traversing Karnataka, Tamil Nadu, Kerala |
  | `Godavari.xlsx` | 353 KB | 1965 – 2018 | Second longest river basin in India (Maharashtra, AP, Telangana) |
  | `Krishna.xlsx` | 342 KB | 1965 – 2018 | Major southern basin spanning Maharashtra, Karnataka, Telangana, AP |
  | `Mahanadi.xlsx`| 352 KB | 1965 – 2018 | East-central basin (Chhattisgarh, Odisha), prone to deltaic surges |
  | `Son.xlsx` | 347 KB | 1965 – 2018 | Major southern tributary of the Ganges flowing through MP, UP, Bihar |

#### Data Dictionary & Schema
| Field Name | Type | Description | Units / Scale | Null Handling / Pre-processing |
| :--- | :--- | :--- | :--- | :--- |
| `Date` | Datetime | Observation timestamp | `YYYY-MM-DD` | Parsed via `pd.to_datetime()`; forms timeseries index |
| `Discharge` | Float | Volumetric rate of water flow passing gauge station | $m^3/s$ (cumecs) | Imputed with column mean; scaled with `MinMaxScaler(0, 1)` |
| `flood runoff` | Float | Surface water runoff exceeding direct soil absorption | $mm$ / depth | Imputed with column mean; fed into ARIMA / LDA vector |
| `daily runoff` | Float | Aggregated cumulative catchment runoff in 24 hours | $mm$ / depth | Imputed with column mean; fed into ARIMA / LDA vector |
| `weekly runoff` | Float | 7-day cumulative rolling catchment volume | $mm$ / depth | Weekly resampled (`W-SUN`), pad-expanded across 7 days |
| `Flood` | Integer / Binary | Inundation risk target label | `0` (Normal) or `1` (High Risk) | Thresholded: values $\ge 0.1 \rightarrow 1$; balanced with `SMOTE` |

---

### 6.2 Meteorology Subdivision Rainfall Dataset
- **File Path:** `app/data/meteorology/imd-rainfall-2021.csv`
- **Source Authority:** Indian Meteorological Department (IMD) / Open Government Data Platform India (`data.gov.in`).
- **Format:** Comma-Separated Values (CSV), UTF-8 encoded.
- **Dataset Size:** ~457 KB (4,298 rows across 36 subdivisions spanning 120 years: 1901–2021).
- **Subdivision Coverage (36 Regions):** Andaman & Nicobar Islands, Arunachal Pradesh, Assam & Meghalaya, Coastal Andhra Pradesh, Coastal Karnataka, East Madhya Pradesh, East Rajasthan, Gangetic West Bengal, Gujarat Region, Haryana Delhi & Chandigarh, Himachal Pradesh, Jammu & Kashmir, Jharkhand, Kerala, Konkan & Goa, Madhya Maharashtra, Marathwada, Matathwada, North Interior Karnataka, Odisha, Punjab, Rayalseema, Saurashtra & Kutch, South Interior Karnataka, Sub Himalayan West Bengal, Tamil Nadu, Telangana, Uttarakhand, Vidarbha, West Madhya Pradesh, West Rajasthan, West Uttar Pradesh, etc.

#### Data Dictionary & Schema
| Column Name | Type | Description | Range / Format | Typical Usage in Pipeline |
| :--- | :--- | :--- | :--- | :--- |
| `SUBDIVISION` | String | Official IMD meteorological subdivision name | Categorical (36 unique names) | Filter key to isolate historical regional sequence |
| `YEAR` | Integer | Observation calendar year | `1901` – `2021` | Temporal index / query filter |
| `JAN` – `DEC` | Float | Total accumulated monthly precipitation | $0.0$ to $2500.0\text{ mm}$ | Inputs to 3-month sliding window sequence generation |
| `ANNUAL` | Float | Total annual cumulative rainfall | $mm$ | Baseline reference & statistical sanity check |
| `JF` | Float | Winter monsoon rainfall (Jan + Feb) | $mm$ | Meteorological seasonal aggregate |
| `MAM` | Float | Pre-monsoon summer rainfall (Mar + Apr + May) | $mm$ | Meteorological seasonal aggregate |
| `JJAS` | Float | Southwest Monsoon primary precipitation (Jun–Sep) | $mm$ | Critical flood & agricultural season aggregate |
| `OND` | Float | Northeast / Retreating monsoon rainfall (Oct–Dec) | $mm$ | Post-monsoon cyclone & coastal rain aggregate |

#### Feature Engineering & Sliding Window Transformation
For deep learning ingestion (`1D-CNN`), the 12 monthly columns are restructured into a rolling lookback tensor:
- **Input Feature Vector ($X$):** $(N, 3, 1)$ containing 3 consecutive months: $[m_{t-3}, m_{t-2}, m_{t-1}]$ (e.g., Jan–Feb–Mar).
- **Ground Truth Target ($y$):** Month $m_t$ (e.g., April).
- **Prediction Target Horizon:** 9 consecutive months (April through December).

---

### 6.3 National Blood Bank Directory Dataset
- **File Path:** `app/data/healthcare/blood-banks-india.csv`
- **Source Authority:** Ministry of Health & Family Welfare (MoHFW) / National Health Portal (e-RaktKosh) / `data.gov.in`.
- **Format:** Comma-Separated Values (CSV), UTF-8 encoded with quoted multiline address strings.
- **Dataset Size:** ~375 KB (3,380+ accredited blood bank and transfusion center facilities across India).

#### Data Dictionary & Schema
| Column Name | Normalized Key | Type | Description / Sample | Pipeline Processing |
| :--- | :--- | :--- | :--- | :--- |
| `Blood Bank Name` | `NAME_COL` | String | Name of healthcare / blood collection center (e.g., *"Rashtrotthana Blood Centre"*) | Stripped and preserved in Title Case |
| `Address` | `ADDRESS_COL` | String | Physical postal address, hospital wing, street, landmark, PIN code | Multi-line clean-up, formatted for one-click copy |
| `City` | `CITY_COL` | String | Municipal town or city name (e.g., *"Bengaluru"*) | Title-cased; normalized index `__norm_city` generated |
| `State` | `STATE_COL` | String | State / Union Territory name (e.g., *"Karnataka"*) | Title-cased; normalized index `__norm_state` generated |
| `Contact ` | `CONTACT_COL` | String | Direct landline or mobile contact numbers (e.g., *"080-26612345"*) | Converted to clickable `tel:` links on the client UI |
| `Helpline` | `Helpline` | String/Int | Facility emergency triage status indicator | Metadata attribute |

#### In-Memory Caching & Fuzzy Normalization
To prevent costly disk I/O during critical emergencies:
1. Ingested globally into Pandas DataFrame `df_blood` on Flask application boot (`routes.py:44`).
2. Unicode NFKD normalization applied to state and city names:
   $$\text{norm}(s) = \text{unicodedata.normalize}('NFKD', s).\text{strip}().\text{lower}()$$
3. Cascading endpoints (`/getStates`, `/getCities`, `/searchBloodBanks`) query shadow normalized indices, with fallback substring and prefix matching if exact match yields zero records.

---

### 6.4 Data Governance, Ethics & Licensing Disclaimers
1. **Academic & Research Integrity:** All data files in `app/data/` originate from open government portals (CWC, IMD, MoHFW) and are incorporated strictly for non-commercial educational and disaster resilience demonstration.
2. **Third-Party Rights Separation:** The MIT License applied to `DSN3099` covers the original application source code and custom model pipelines. All underlying government datasets remain governed under the **National Data Sharing and Accessibility Policy (NDSAP)** and respective governmental copyright.
3. **Data Verification Protocol:** Blood bank records and phone numbers are sourced from public registers; the UI explicitly advises users to confirm operational readiness through national emergency dispatch (`112`) in active critical situations.

---

## 7. Non-Functional Requirements (NFR)

### 7.1 Performance & Latency
- **In-Memory Caching:** The blood bank database (`375 KB`, 2,500+ records) is loaded once at server startup into memory (`df_blood`), providing sub-20ms lookup latency.
- **CNN Model Persistence:** Deep learning weights are cached in `app/trained/rainfall_cnn_<region>.h5`. Subsequent predictions for identical subdivisions load instantly in $< 350\text{ ms}$ without repeating 20-epoch training.
- **Asynchronous Plot Generation:** Dynamic Matplotlib figures use the headless `'Agg'` backend and close explicit figure objects (`plt.close(fig)`) immediately to eliminate RAM memory leaks.

### 7.2 Visual Aesthetics & User Experience (UX)
- **Glassmorphism Design System:** Built on unified CSS variables (`--glass-bg`, `--glass-border`, `--accent-cyan`, `--accent-blue`, `--accent-red`).
- **High Information Hierarchy:** Crucial emergency information (risk labels, phone numbers) rendered with high contrast against the dark `#0a0e1a` backdrop.
- **Zero Heavy Framework Bloat:** 100% Vanilla JavaScript and Vanilla CSS3 — zero dependence on external heavy front-end runtime libraries.

### 7.3 Reliability, Safety & Ethics
- **Explicit Prototype Disclaimers:** Clear disclaimer banners placed on both the **Incident Reporting** simulation and the **Blood Bank** directory to clarify that:
  - Incident reports do not dispatch actual civic forces.
  - Emergency contact numbers should be cross-verified via primary national helplines (`112`).
- **Input Sanitization & Safe Defaults:** All user inputs (dates, subdivisions, states, cities) are normalized with Unicode NFKD normalization, lowercase stripping, and fallback handlers to prevent unhandled application exceptions.

---

## 8. Technology Stack Summary

| Layer | Technology | Purpose & Rationale |
| :--- | :--- | :--- |
| **Frontend Framework** | Jinja2 + HTML5 | Server-side templating with modular layout inheritance (`base.html`) |
| **Frontend Styling** | Vanilla CSS3 (Custom Glassmorphic System) | High-performance, rich aesthetic dark theme without bulky external dependencies |
| **Frontend Logic** | Vanilla JavaScript (ES6+) | Instant dynamic filtering, clipboard actions, geolocation simulation |
| **Backend Core** | Python 3.10+, Flask 3.1.0, Werkzeug | Lightweight, extensible WSGI web server and blueprint routing |
| **Hydrology ML** | Statsmodels (`ARIMA`), Scikit-Learn (`LDA`), Imblearn (`SMOTE`) | Robust time-series projection and class-balanced flood risk categorization |
| **Meteorology ML**| TensorFlow/Keras (`1D-CNN`), Scikit-Learn (`RandomForestRegressor`) | Deep temporal feature extraction and comparative regression benchmarking |
| **Data Engine** | Pandas, NumPy, OpenPyXL | Excel/CSV ingestion, datetime indexing, resampling, and vectorization |
| **Visualization** | Matplotlib (`Agg` backend) | Headless server-side rendering of responsive time-series and comparative bar charts |

---

## 9. Strategic Roadmap & Future Enhancements

### Phase 1: High-Availability Enhancements (Near-Term)
- [ ] Migrate local `.png` chart saving from file system overwrite to in-memory Base64 data URI streaming to eliminate concurrent-user file lock collisions.
- [ ] Implement SQLite/PostgreSQL layer for real user persistence in incident reporting and volunteer registration.

### Phase 2: Hyperlocal Real-Time Integrations (Mid-Term)
- [ ] Integrate OpenWeatherMap / IMD Real-Time Weather APIs for live 24-hour precipitation radar maps.
- [ ] Integrate CWC / India-WRIS live water-level telemetry APIs.
- [ ] Incorporate Leaflet.js / OpenStreetMap interactive vector map for geographic flood boundary rendering.

### Phase 3: Community Dispatch & Emergency Broadcast (Long-Term)
- [ ] SMS / WhatsApp Alert dispatch integration via Twilio or government CAP (Common Alerting Protocol) feeds.
- [ ] Progressive Web App (PWA) offline service workers caching SOP guidelines and emergency phone numbers for zero-connectivity situations.

