# Farmer Registry Technical Design Document

This document serves as the exhaustive technical reference for the OpenG2P Farmer Registry extension. It outlines the architectural design, Python data models, exact SQL tables and columns, UI layout metadata, data collection strategies via ODK, and the background asynchronous workflows.

---

## 1. Entity Design & Schemas

The Farmer Registry implements a relational structure extending the core OpenG2P architecture. Every core domain entity maps to three separate physical tables to facilitate the intake-to-master workflow and historical versioning:
1. `g2p_intake_form_*` (Raw, unverified data)
2. `g2p_register_*` (Master data, verified via AWE)
3. `g2p_register_history_*` (Historical snapshots)

### 1.1 Entity Relationship Diagram (ERD)

```mermaid
erDiagram
    FARMER ||--o{ LAND : owns
    FARMER ||--o| HOUSEHOLD : "belongs to (or heads)"
    FARMER ||--o{ LIVESTOCK : owns
    FARMER ||--o| FARM_INPUTS : uses
    FARMER ||--o| MEMBERSHIP_DETAILS : has
    FARMER ||--o{ CONSENT_REQUEST : issues
    HOUSEHOLD ||--o{ HOUSEHOLD_MEMBER : contains
    LAND ||--o{ CROP : plants
    CONSENT_REQUEST ||--o{ CONSENT_RECEIPT : yields
```

---

### 1.2 Core Foundation Fields (Inherited)
The registry leverages OpenG2P's base classes. Entities inheriting `G2PPerson` and `G2PGeo` automatically receive the following columns across their Intake, Master, and History tables.

| Base Model | Column Name | Type | Description |
| :--- | :--- | :--- | :--- |
| **`G2PPerson`** | `foundational_id` | String | |
| | `first_name`, `middle_name`, `last_name` | String | English / Latin characters |
| | `gender` | Enum | `MALE`, `FEMALE`, `OTHERS` |
| | `birth_date` | Date | Gregorian birth date |
| | `phone_numbers`, `emails` | JSON / Relational | Contact lists |
| | `marital_status` | String | |
| | `education_level` | String | |
| | `registration_date` | Date | |
| **`G2PGeo`** | `latitude`, `longitude`, `altitude`| Numeric | Standard GPS tracking |
| | `geo_lowest_level_value_id` | String | Reference to Master Data Geo node |
| | `geo_code_hierarchy_json` | JSON | Denormalized path array |

---

### 1.3 Exhaustive Table Dictionary

#### **Farmer**
**Registers:** `G2PRegisterFarmer`, `G2PIntakeFormFarmer`, `G2PRegisterHistoryFarmer`
**Tables:** `g2p_register_farmers`, `g2p_intake_form_farmers`, `g2p_register_history_farmers`
**Inherits:** `G2PPerson`, `G2PGeo`

| Column Name | Type | Description |
| :--- | :--- | :--- |
| `state` | String (`FarmerStateEnum`) | Workflow state (`PENDING`, `APPROVED`, `REJECTED`, etc.) |
| `import_source` | String (`FarmerImportSourceEnum`) | Origin (`INTAKE_FORM`, `IMPORT_FILE`, `PARTNER`) |
| `is_duplicated` | Boolean | True if flagged as duplicate |
| `birth_date_ec` | String | Ethiopian calendar birth date (`YYYY-MM-DD`, allows month 13 "Pagumen") |
| `estimated_age` | Integer | |
| `has_personal_phone` | Boolean | |
| `disabled`, `disability_type`, `disability_severity` | Boolean / String | |
| `source_of_income`, `source_of_income_other` | String | Primary income mechanism |
| `language_spoken`, `local_language` | String | |
| `national_id_masked` | String | Obfuscated ID |
| `is_psnp_user` | Boolean | Safety Net Programme beneficiary |
| `is_household_head` | Boolean | |
| `first_name_amh`, `middle_name_amh`, `last_name_amh` | String | Amharic Name (áŠ áˆ›áˆ­áŠ›) |
| `first_name_om`, `middle_name_om`, `last_name_om` | String | Afaan Oromo Name |
| `father_first_name`, `father_middle_name`, `father_last_name`| String | Father's full name (Gen 1 parity) |
| `enumerator_name`, `enumerator_user_id` | String | ODK collector details |
| `data_collection_date` | Date | ODK collection timestamp |
| `enumerator_latitude`, `enumerator_longitude`, `enumerator_altitude`, `enumerator_accuracy` | Numeric | Exact GPS capture from ODK tablet |
| `total_land_area`, `total_land_owned_area`, `total_land_rent_area`, `total_land_crop_sharing_area` | Numeric(16,6)| Recomputed rollups via Domain Service |
| `land_ownership` | String | Enum (`FarmerLandOwnershipEnum`) |
| `region_name`, `zone_name`, `woreda_name`, `kebele_name` | String | Flattened UI locations for quick search listing |
| `woreda_level_value_id` | String | Raw geo ID for cascading Woreda dropdowns |

#### **Household & Household Member**
**Tables:** `g2p_register_households`, `g2p_register_household_members` (and intake/history equivalents)

| Table | Column Name | Type | Description |
| :--- | :--- | :--- | :--- |
| **Household** | `household_head` | String | Reference to head |
| (Inherits Geo) | `size_of_group` | Integer | Total count |
| | `number_of_children`, `number_of_female_members`, `number_of_male_members` | Integer | Demographics |
| | `father_included`, `mother_included`, `other_land_owner` | Boolean | Flags |
| **Member** | `is_disabled` | Boolean | |
| (Inherits Person)| `birth_date_ec` | String | Ethiopian date of birth |

#### **Land & Crop**
**Tables:** `g2p_register_lands`, `g2p_register_crops` (and intake/history equivalents)

| Table | Column Name | Type | Description |
| :--- | :--- | :--- | :--- |
| **Land** | `land_ownership_type` | String | `OWNED`, `RENTED`, `CROP_SHARING` |
| (Inherits Geo) | `area_in_hectare`, `land_size` | Numeric | Parcel measurements |
| | `unit` | String | e.g. Hectares, Timad |
| | `land_kebele` | String | Location |
| | `certificate_provided` | Boolean | |
| | `certificate_storage_id` | Text | Reference to Minio object |
| | `soil_fertility`, `current_land_use`, `farming_type`| String | |
| | `year_of_acquisition`, `means_of_acquisition` | Integer / String | |
| | `land_id` | String | Enumerator parcel identifier |
| **Crop** | `commodity` | String | Crop type/ID |
| | `planted_date` | Date | Gregorian date |
| | `planted_date_ec` | String | Ethiopian date |
| | `season`, `end_use` | String | |

#### **Livestock, Farm Inputs, & Membership Details**
**Tables:** `g2p_register_livestocks`, `g2p_register_farm_inputs`, `g2p_register_membership_details`

| Table | Column Name | Type | Description |
| :--- | :--- | :--- | :--- |
| **Livestock** | `livestock_type`, `breed` | String | Species details |
| | `head_count` | Integer | Animal count |
| | `livestock_system`, `gender`, `body_condition`, `production_type` | String | |
| **Farm Inputs** | `fertilizer_use`, `pesticide_use`, `insecticide_use`, `improved_seed_use` | Boolean | Usage flags |
| | `amount_fertilizer_utilized`, `amount_pesticide_utilized`, etc. | Numeric | Volumes |
| | `water_source` | String | e.g. Rainfed, Irrigation GW/Surface |
| | `access_to_machinery`, `access_to_finance` | Boolean | |
| **Membership**| `is_primary_cooperative_member`, `primary_cooperative_name` | Boolean / String | Cooperative details |
| | `is_cooperative_union_member`, `cooperative_union_name` | Boolean / String | Union details |
| | `is_farmer_cluster_member`, `farmer_cluster_role` | Boolean / String | Cluster details |
| | `primary_commodity` | String | |

#### **Consent Tracking**
**Tables:** `g2p_register_consent_requests`, `g2p_register_consent_receipts`

| Table | Column Name | Type | Description |
| :--- | :--- | :--- | :--- |
| **Request** | `consent_type`, `consent_partner_name` | String | Originating partner |
| | `purpose`, `allowed_data_fields` | Text | Scope |
| | `validity_from`, `validity_to` | DateTime | Active window |
| | `originated_from`, `status` | String | System origin / Enum status |
| | `rejection_reason` | Text | |
| **Receipt** | `related_consent_request_id` | String | `functional_record_id` map |
| | `status` | String | Enum status |
| | `attribute_list`, `signature` | Text | Captured cryptographic signature |
| | `signature_algorithm` | String | |
| | `signed_at` | DateTime | |

---

## 2. SQL Metadata, UI Layouts, and Views

The OpenG2P Staff Portal relies entirely on declarative SQL data (Seed SQL) to dynamically construct input forms, table views, and layout panels.

### 2.1 Search and Filtering (`zz_farmer_list_view.sql`)
The list view card is defined via JSON arrays pushed to `g2p_register_schemas`:
- **`search_result_schema`**: Plucks `region_name`, `zone_name`, `woreda_name`, `kebele_name`, `state`, `import_source`, and `is_duplicated` from the flat farmer row.
- **`filter_schema`**: Maps query capabilities:
  - Text fields (`first_name`, `last_name` with `eq`, `contains`)
  - Dropdowns (`state`, `import_source`, `is_duplicated`, `record_status` with `eq`, `in`)

### 2.2 Intake & Register UI Definition (`g2p_intake_form_ui_tabs.sql` & `zz_farmer_*_layout.sql`)
The interface is split into contextual tabs utilizing UI Schema patterns.
- **Farmer Intake Tab** (`farmer_intake_tab`): Core panel holding sub-tabs.
- **Consent Tabs** (`farmer_consent_requests_intake_tab`): Intentionally suppressed from standard view via `zz_farmer_hidden_tabs.sql`.
- **Dynamic Headers** (`zz_farmer_header_layout.sql`): Overrides the default OpenG2P header with a custom Farmer header. It renders the `status` utilizing a dynamic color scale (`PENDING` = Orange, `APPROVED` = Green).
- **Embedded Tables**: The Land (`zz_farmer_land_layout.sql`) and Crop UI definitions rely on embedded `list` schema widgets to permit multiple records tied back to a single Farmer ID.

---

## 3. ODK Integration & Synchronization Flow

The field data collection is powered by an XLSForm v2 spreadsheet (`ATI_Farmers_Profile_ODK_Form_v2.xlsx`) deployed to **ODK Central**.

### 3.1 Flowchart: From Tablet to Registry
```mermaid
flowchart TD
    subgraph "Field Level"
        A["Enumerator Tablet (ODK Collect)"]
    end
    
    subgraph "ODK Central Server"
        B["Centralised Database"]
    end
    
    subgraph "Integration Middleware"
        C["Webhook Trigger / Polling"]
        D["Payload Transformer / Mapper"]
    end
    
    subgraph "OpenG2P Gen 2 API"
        E["POST /api/intake-form/farmer/submission"]
    end
    
    subgraph "Registry Postgres"
        F[("g2p_intake_form_farmers")]
        G[("g2p_intake_form_lands...")]
    end

    A -- "Submit Forms (Offline/Sync)" --> B
    B -- "JSON Event" --> C
    C --> D
    D -- "Maps ODK names to Model Columns (e.g., date_of_birth_ec -> birth_date_ec)" --> E
    E -- "Persists via Intake Data Service" --> F
    E -- "Persists 1:N repeats" --> G
```

---

## 4. Approval Workflow Engine (AWE) & Celery Workflows

The promotion of unverified Intake data to verified Master data is handled asynchronously via the **Approval Workflow Engine (AWE)** and **Celery**. 

### 4.1 State Diagram: Record Lifecycle
```mermaid
stateDiagram-v2
    [*] --> INTAKE_CREATED
    
    state INTAKE_CREATED {
        direction LR
        Draft --> PENDING : Submit
    }
    
    INTAKE_CREATED --> AWE_WORKFLOW : AWE captures Request
    
    state AWE_WORKFLOW {
        PENDING --> APPROVED : Supervisor Approval via UI
        PENDING --> REJECTED : Supervisor Rejection
    }
    
    AWE_WORKFLOW --> REGISTRY_WEBHOOK : Fires HTTP POST to /awe/webhooks/decision
    
    state REGISTRY_WEBHOOK {
        Updates_Intake_State --> Sets_Ingest_Flag_To_Pending
    }
    
    REGISTRY_WEBHOOK --> CELERY_POLLING : Wait (Max 20s)
    
    state CELERY_POLLING {
        direction LR
        register_ingest_process_status_PENDING --> register_ingest_process_status_PROCESSED : Celery Worker Executes
    }
    
    CELERY_POLLING --> MASTER_TABLES : Migrates Data
    
    state MASTER_TABLES {
        g2p_intake_form_farmers --> g2p_register_farmers
        g2p_intake_form_lands --> g2p_register_lands
        Domain_Service_Rollup --> Updates_Total_Land_Area
    }
    
    MASTER_TABLES --> [*]
```

### 4.2 Workflow Execution Specifics
- **Webhook Location:** The cluster uses the internal address `http://farmer-registry-staff-api:8000/awe/webhooks/decision` for secure, inter-pod event transmission.
- **Celery Polling:** The `register_ingest` beat executes every 20 seconds, scanning for intake rows where `approval_status = APPROVED` and `register_ingest_process_status = PENDING`.
- **Domain Service Hooks:** During the Celery transfer, hooks such as `G2PRegisterDomainServiceLand.post_approve` are fired to recalculate complex aggregations (e.g., summing all `area_in_hectare` to update `total_land_area` on the Farmer).
