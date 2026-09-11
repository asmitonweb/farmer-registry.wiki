# Complete Backend Implementation: `api/master-data/get-all-g2p-geo-levels`

## Architecture Overview

This endpoint flows through **3 layers**:

```mermaid
flowchart LR
    A["Browser<br/>(geo-hierarchy widget)"] -->|POST /api/master-data/<br/>get-all-g2p-geo-levels| B["Next.js BFF<br/>(staff-ui route)"]
    B -->|POST /geo/get_all_geo_levels| C["Master Data API<br/>(FastAPI)"]
    C -->|SELECT * FROM<br/>g2p_geo_levels| D[(PostgreSQL)]
```

---

## Layer 1 — Database (PostgreSQL)

### Table: `g2p_geo_levels`

Source: [`g2p_geo.py`](file:///d:/WORK/Protean/OpenG2P/openg2p-workspace/master-data-service/master-data-api/src/openg2p_gen2_master_data/models/g2p_geo.py)

```python
class G2PGeoLevel(BaseORMModel):
    __tablename__ = "g2p_geo_levels"

    level_id: Mapped[str] = mapped_column(String, primary_key=True, default=lambda: str(uuid.uuid4()))
    level_mnemonic: Mapped[str] = mapped_column(String, nullable=False, unique=True, index=True)
    parent_level_id: Mapped[str] = mapped_column(String, nullable=True, index=True)

    # Human-facing label ("Province" instead of slug "province")
    display_name: Mapped[str] = mapped_column(String, nullable=True)
    display_name_i18n: Mapped[dict] = mapped_column(JSONB, nullable=True)

    # Structure vintage (administrative structures change over time)
    version: Mapped[str] = mapped_column(String, nullable=True, index=True)
    valid_from: Mapped[date] = mapped_column(Date, nullable=True)
    valid_to: Mapped[date] = mapped_column(Date, nullable=True)
```

### Table: `g2p_geo_level_values` (companion, used by `geo-level-values`)

```python
class G2PGeoLevelValue(BaseORMModel):
    __tablename__ = "g2p_geo_level_values"

    level_value_id: Mapped[str] = mapped_column(String, primary_key=True, ...)
    level_id: Mapped[str] = mapped_column(String, nullable=False, index=True)
    level_value_mnemonic: Mapped[str] = mapped_column(String, nullable=False, index=True)
    parent_level_value_id: Mapped[str] = mapped_column(String, nullable=True, index=True)
    pcode: Mapped[str] = mapped_column(String, nullable=True, index=True)
    pcode_source: Mapped[str] = mapped_column(String, nullable=True)
    boundary_uri: Mapped[str] = mapped_column(String, nullable=True)
    boundary_simplified_uri: Mapped[str] = mapped_column(String, nullable=True)
    display_name: Mapped[str] = mapped_column(String, nullable=True)
    display_name_i18n: Mapped[dict] = mapped_column(JSONB, nullable=True)
    version: Mapped[str] = mapped_column(String, nullable=True, index=True)
    valid_from: Mapped[date] = mapped_column(Date, nullable=True)
    valid_to: Mapped[date] = mapped_column(Date, nullable=True)
```

---

## Layer 2 — Master Data API (FastAPI / Python)

### 2a. Schemas (Pydantic)

Source: [`g2p_geo.py` (schemas)](file:///d:/WORK/Protean/OpenG2P/openg2p-workspace/master-data-service/master-data-api/src/openg2p_gen2_master_data/schemas/g2p_geo.py)

```python
from pydantic import BaseModel
from openg2p_fastapi_common.schemas import (
    G2PRequest, G2PRequestBody, G2PResponse, G2PResponseBody, G2PResponseHeader,
)

# ── Data Transfer Objects ──

class GeoLevelData(BaseModel):
    level_id: str
    level_mnemonic: str
    parent_level_id: Optional[str] = None
    display_name: Optional[str] = None
    display_name_i18n: Optional[Dict[str, Any]] = None
    version: Optional[str] = None
    valid_from: Optional[date] = None
    valid_to: Optional[date] = None

# ── Request ──

class GetAllGeoLevelsRequestPayload(BaseModel):
    pass  # No filter parameters needed

class GetAllGeoLevelsRequestBody(G2PRequestBody):
    request_payload: GetAllGeoLevelsRequestPayload

class GetAllGeoLevelsRequest(G2PRequest):
    request_body: GetAllGeoLevelsRequestBody

# ── Response ──

class GetAllGeoLevelsResponseBody(G2PResponseBody):
    response_payload: List[GeoLevelData]

class GetAllGeoLevelsResponse(G2PResponse):
    response_header: G2PResponseHeader
    response_body: GetAllGeoLevelsResponseBody
```

### 2b. Service Layer

Source: [`g2p_geo_service.py`](file:///d:/WORK/Protean/OpenG2P/openg2p-workspace/master-data-service/master-data-api/src/openg2p_gen2_master_data/services/g2p_geo_service.py#L78-L88)

```python
class G2PGeoService(BaseService):

    @staticmethod
    def _to_level_data(level: G2PGeoLevel) -> GeoLevelData:
        return GeoLevelData(
            level_id=level.level_id,
            level_mnemonic=level.level_mnemonic,
            parent_level_id=level.parent_level_id,
            display_name=level.display_name,
            display_name_i18n=level.display_name_i18n,
            version=level.version,
            valid_from=level.valid_from,
            valid_to=level.valid_to,
        )

    async def get_all_geo_levels(self) -> List[GeoLevelData]:
        """Get all geo levels with their parent level IDs."""
        async with get_session_maker()() as session:
            query = select(G2PGeoLevel)
            levels = (await session.execute(query)).scalars().all()
            return [self._to_level_data(level) for level in levels]
```

> [!NOTE]
> This is a simple `SELECT * FROM g2p_geo_levels` — no filtering, no data-policy enforcement. The hierarchy itself is public metadata. Data-policy filtering is only applied to `get_geo_level_values`.

### 2c. Controller (Router)

Source: [`g2p_geo_controller.py`](file:///d:/WORK/Protean/OpenG2P/openg2p-workspace/master-data-service/master-data-api/src/openg2p_gen2_master_data/controllers/g2p_geo_controller.py#L61-L151)

```python
class G2PGeoController(BaseController):

    def __init__(self, **kwargs):
        super().__init__(**kwargs)
        self.router.tags += ["/geo"]
        self.geo_service = G2PGeoService.get_component()
        self.request_response_helper = RequestResponseHelper().get_component()
        self.router.prefix = "/geo"

        self.router.add_api_route(
            "/get_all_geo_levels",
            self.get_all_geo_levels,
            responses={200: {"model": GetAllGeoLevelsResponse}},
            methods=["POST"],
        )
        # ... other routes omitted ...

    @require_permissions({})  # Auth only, no specific permissions
    async def get_all_geo_levels(
        self,
        get_all_geo_levels_request: GetAllGeoLevelsRequest,
    ) -> GetAllGeoLevelsResponse:
        _logger.debug("Get All Geo Levels Request: %s", get_all_geo_levels_request)
        try:
            geo_levels = await self.geo_service.get_all_geo_levels()
            return self.request_response_helper.construct_all_geo_levels_success_response(
                get_all_geo_levels_request, geo_levels
            )
        except Exception as e:
            _logger.error("Error getting all geo levels: %s", str(e), exc_info=True)
            return self.request_response_helper.construct_all_geo_levels_error_response(
                e, get_all_geo_levels_request
            )
```

### 2d. Response Helper

Source: [`request_response_helper.py`](file:///d:/WORK/Protean/OpenG2P/openg2p-workspace/master-data-service/master-data-api/src/openg2p_gen2_master_data/helpers/request_response_helper.py#L80-L157)

```python
class RequestResponseHelper(BaseService):

    def construct_all_geo_levels_success_response(
        self,
        g2p_request: GetAllGeoLevelsRequest,
        levels: List[GeoLevelData],
    ) -> GetAllGeoLevelsResponse:
        request_id = g2p_request.request_header.request_id if g2p_request.request_header else ""
        response_header = G2PResponseHeader(
            request_id=request_id,
            response_status=G2PResponseStatus.SUCCESS,
            response_error_code="",
            response_error_message="",
            response_timestamp=datetime.now(),
        )
        response_body = GetAllGeoLevelsResponseBody(
            pagination_response=None,
            response_payload=levels,
        )
        return GetAllGeoLevelsResponse(
            response_header=response_header,
            response_body=response_body,
        )

    def construct_all_geo_levels_error_response(
        self,
        error: Exception,
        g2p_request: GetAllGeoLevelsRequest = None,
    ) -> GetAllGeoLevelsResponse:
        if hasattr(error, "code") and hasattr(error, "message"):
            error_code = str(error.code)
            error_message = error.message
        else:
            error_code = "500"
            error_message = str(error)

        request_id = ""
        if g2p_request and g2p_request.request_header:
            request_id = g2p_request.request_header.request_id

        response_header = G2PResponseHeader(
            request_id=request_id,
            response_status=G2PResponseStatus.ERROR,
            response_error_code=error_code,
            response_error_message=error_message,
            response_timestamp=datetime.now(),
        )
        response_body = GetAllGeoLevelsResponseBody(
            pagination_response=None,
            response_payload=[],
        )
        return GetAllGeoLevelsResponse(
            response_header=response_header,
            response_body=response_body,
        )
```

---

## Layer 3 — Next.js BFF (Staff UI Proxy)

### 3a. API Route

Source: [`route.ts`](file:///d:/WORK/Protean/OpenG2P/openg2p-workspace/farmer-registry-coss/ui/staff-ui/src/app/api/master-data/get-all-g2p-geo-levels/route.ts)

```typescript
// src/app/api/master-data/get-all-g2p-geo-levels/route.ts
import { NextRequest } from "next/server";
import { proxyToBackend } from "@/app/api/_lib/backend-proxy";

export async function POST(req: NextRequest) {
    return proxyToBackend({
        req,
        backend: "masterdata",
        targetEndpoint: '/geo/get_all_geo_levels',
        buildPayload: (body) => ({
            pagination_request: {
                current_page: body.current_page ?? 1,
                page_size: body.page_size ?? 20,
                sort_by: body.sort_by ?? "",
                filter_by: body.filter_by ?? "",
                search_text: body.search_text ?? "",
            },
            request_payload: {
            }
        })
    });
}
```

### 3b. Backend Proxy Utility

Source: [`backend-proxy.ts`](file:///d:/WORK/Protean/OpenG2P/openg2p-workspace/farmer-registry-coss/ui/staff-ui/src/app/api/_lib/backend-proxy.ts)

The proxy:
1. Authenticates the request via `requireAuth(req)`
2. Wraps the payload with G2P standard request headers (`request_header` + `request_body`)
3. Forwards to `masterdataBackendApiUrl + /geo/get_all_geo_levels`
4. Extracts `response_body.response_payload` from the G2P envelope and returns it as JSON

### 3c. Backend Config

Source: [`backend-config.ts`](file:///d:/WORK/Protean/OpenG2P/openg2p-workspace/farmer-registry-coss/ui/staff-ui/src/app/api/_lib/backend-config.ts)

```typescript
export function getBackendConfig() {
    const env = getServerEnv();
    return {
        backendApiUrl: env.backendApiUrl,
        masterdataBackendApiUrl: env.masterdataBackendApiUrl,  // e.g. http://master-data-api:8000
        // ...
    };
}
```

---

## What to Implement in Other Registries

To replicate this in another registry, you need **two things**:

### ✅ 1. Next.js BFF API Route (in the staff-ui)

Create this directory & file in the staff-ui of the new registry:

```
src/app/api/master-data/get-all-g2p-geo-levels/route.ts
```

```typescript
import { NextRequest } from "next/server";
import { proxyToBackend } from "@/app/api/_lib/backend-proxy";

export async function POST(req: NextRequest) {
    return proxyToBackend({
        req,
        backend: "masterdata",
        targetEndpoint: '/geo/get_all_geo_levels',
        buildPayload: (body) => ({
            pagination_request: {
                current_page: body.current_page ?? 1,
                page_size: body.page_size ?? 20,
                sort_by: body.sort_by ?? "",
                filter_by: body.filter_by ?? "",
                search_text: body.search_text ?? "",
            },
            request_payload: {}
        })
    });
}
```

And the companion for `geo-level-values`:

```
src/app/api/master-data/geo-level-values/route.ts
```

```typescript
import { NextRequest } from "next/server";
import { proxyToBackend } from "@/app/api/_lib/backend-proxy";

export async function POST(req: NextRequest) {
    return proxyToBackend({
        req,
        backend: "masterdata",
        targetEndpoint: '/geo/get_geo_level_values',
        buildPayload: (body) => ({
            pagination_request: {
                current_page: body.current_page ?? 1,
                page_size: body.page_size ?? 20,
                sort_by: body.sort_by ?? "",
                filter_by: body.filter_by ?? "",
                search_text: body.search_text ?? "",
            },
            request_payload: {
                level_id: body.level_id,
                parent_level_value_id: body.parent_level_value_id ?? "",
            }
        })
    });
}
```

### ✅ 2. Ensure `backend-proxy.ts` and `backend-config.ts` exist

The new registry must have:
- [`backend-proxy.ts`](file:///d:/WORK/Protean/OpenG2P/openg2p-workspace/farmer-registry-coss/ui/staff-ui/src/app/api/_lib/backend-proxy.ts) — the shared proxy utility
- [`backend-config.ts`](file:///d:/WORK/Protean/OpenG2P/openg2p-workspace/farmer-registry-coss/ui/staff-ui/src/app/api/_lib/backend-config.ts) — which reads `masterdataBackendApiUrl` from env
- [`backend-request.ts`](file:///d:/WORK/Protean/OpenG2P/openg2p-workspace/farmer-registry-coss/ui/staff-ui/src/app/api/_lib/backend-request.ts) — wraps payloads in G2P standard format

### ✅ 3. No backend Python changes needed

The **Master Data API** (`master-data-service`) is a **shared service** — it already exposes `POST /geo/get_all_geo_levels`. All registries point at the same master-data-service instance. You only need the BFF proxy routes.

### ✅ 4. Environment Variable

Ensure the env config for the new registry includes:

```
MASTERDATA_BACKEND_API_URL=http://master-data-api:8000   # or whatever hostname applies
```

---

## Request/Response Wire Format

### Request (from browser → BFF)

```json
POST /api/master-data/get-all-g2p-geo-levels
Content-Type: application/json

{}
```

### Request (BFF → Master Data API)

```json
POST /geo/get_all_geo_levels
Content-Type: application/json

{
  "request_header": {
    "sender_app_mnemonic": "Registry Staff Portal UI",
    "sender_app_url": "https://registry.example.org",
    "request_id": "550e8400-e29b-41d4-a716-446655440000",
    "request_timestamp": "2026-09-11T10:00:00.000Z"
  },
  "request_body": {
    "pagination_request": {
      "current_page": 1,
      "page_size": 20,
      "sort_by": "",
      "filter_by": "",
      "search_text": ""
    },
    "request_payload": {}
  }
}
```

### Response (Master Data API → BFF → browser)

```json
{
  "response_header": {
    "request_id": "550e8400-e29b-41d4-a716-446655440000",
    "response_status": "SUCCESS",
    "response_error_code": "",
    "response_error_message": "",
    "response_timestamp": "2026-09-11T10:00:01.000Z"
  },
  "response_body": {
    "pagination_response": null,
    "response_payload": [
      {
        "level_id": "l0",
        "level_mnemonic": "country",
        "parent_level_id": null,
        "display_name": "Country",
        "display_name_i18n": null,
        "version": null,
        "valid_from": null,
        "valid_to": null
      },
      {
        "level_id": "l1",
        "level_mnemonic": "region",
        "parent_level_id": "l0",
        "display_name": "Region",
        "display_name_i18n": null,
        "version": null,
        "valid_from": null,
        "valid_to": null
      }
    ]
  }
}
```

The BFF strips the G2P envelope and returns just the `response_payload` array to the browser.

---

## File Index (all source files)

| Layer | File | Purpose |
|-------|------|---------|
| Model | [`g2p_geo.py`](file:///d:/WORK/Protean/OpenG2P/openg2p-workspace/master-data-service/master-data-api/src/openg2p_gen2_master_data/models/g2p_geo.py) | SQLAlchemy ORM models for `g2p_geo_levels` and `g2p_geo_level_values` |
| Schema | [`g2p_geo.py`](file:///d:/WORK/Protean/OpenG2P/openg2p-workspace/master-data-service/master-data-api/src/openg2p_gen2_master_data/schemas/g2p_geo.py) | Pydantic request/response schemas |
| Service | [`g2p_geo_service.py`](file:///d:/WORK/Protean/OpenG2P/openg2p-workspace/master-data-service/master-data-api/src/openg2p_gen2_master_data/services/g2p_geo_service.py) | Business logic & DB queries |
| Controller | [`g2p_geo_controller.py`](file:///d:/WORK/Protean/OpenG2P/openg2p-workspace/master-data-service/master-data-api/src/openg2p_gen2_master_data/controllers/g2p_geo_controller.py) | FastAPI route handler |
| Helper | [`request_response_helper.py`](file:///d:/WORK/Protean/OpenG2P/openg2p-workspace/master-data-service/master-data-api/src/openg2p_gen2_master_data/helpers/request_response_helper.py) | G2P envelope construction |
| Repository | [`geo_level_value_repository.py`](file:///d:/WORK/Protean/OpenG2P/openg2p-workspace/master-data-service/master-data-api/src/openg2p_gen2_master_data/repositories/geo_level_value_repository.py) | Data policy → SQL translation (for values only) |
| BFF Route | [`route.ts` (geo-levels)](file:///d:/WORK/Protean/OpenG2P/openg2p-workspace/farmer-registry-coss/ui/staff-ui/src/app/api/master-data/get-all-g2p-geo-levels/route.ts) | Next.js proxy route |
| BFF Route | [`route.ts` (values)](file:///d:/WORK/Protean/OpenG2P/openg2p-workspace/farmer-registry-coss/ui/staff-ui/src/app/api/master-data/geo-level-values/route.ts) | Next.js proxy route for values |
| BFF Proxy | [`backend-proxy.ts`](file:///d:/WORK/Protean/OpenG2P/openg2p-workspace/farmer-registry-coss/ui/staff-ui/src/app/api/_lib/backend-proxy.ts) | Shared proxy utility |
| BFF Config | [`backend-config.ts`](file:///d:/WORK/Protean/OpenG2P/openg2p-workspace/farmer-registry-coss/ui/staff-ui/src/app/api/_lib/backend-config.ts) | Backend URL config |
| BFF Request | [`backend-request.ts`](file:///d:/WORK/Protean/OpenG2P/openg2p-workspace/farmer-registry-coss/ui/staff-ui/src/app/api/_lib/backend-request.ts) | G2P request envelope builder |
