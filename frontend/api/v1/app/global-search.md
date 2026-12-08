# Global Search API (BETA)

Domain: `App portal`

Base route:

`/api/v1/app/{company}/search`

The top-bar search. It searches the resources of **one module** for the signed-in staff user and
returns a short list of hits per resource. It sits in the app-portal group with the other
`/app/{company}` routes and needs **no route-level permission**; what comes back is limited as
follows:

- A resource is searched only if the caller holds that resource's **view permission** (listed below).
- Rows are limited to the route company and, for models that support it, to the caller's **allocated
  properties**.

## Endpoints

- `GET /search` - search a module
- `GET /search/resources?module=` - the resources the caller may search in a module (for the refine multiselect)

## Search

`GET /api/v1/app/{company}/search`

### Query params

| Param | Type | Notes |
|---|---|---|
| `q` | string, required | 2 to 100 characters |
| `module` | string, required | `property-management` or `access-management` |
| `resources[]` | array of keys, optional | Must be keys of that module (see below). Empty or absent means every resource the caller may view |
| `created_from` | date, optional | Rows created on or after the start of this day |
| `created_to` | date, optional | Rows created up to the end of this day. Must be on or after `created_from` |
| `limit` | integer, optional | 1 to 10, default 5. Applies **per resource** |

### Resources per module

| Module | `key` | `label` | Permission needed |
|---|---|---|---|
| `property-management` | `lease` | Leases | `view-lease` |
| `property-management` | `leaseapplication` | Lease applications | `view-lease-application` |
| `property-management` | `facilityinvoice` | Invoices | `view-facility-invoice` |
| `property-management` | `facilityreceipt` | Receipts | `view-facility-receipt` |
| `property-management` | `facilitycreditnote` | Credit notes | `view-facility-credit-note` |
| `property-management` | `facilitybill` | Bills | `view-facility-bill` |
| `property-management` | `facilitypaymentvoucher` | Payment vouchers | `view-facility-payment-voucher` |
| `property-management` | `facilityticket` | Tickets | `view-facility-ticket` |
| `property-management` | `facility` | Properties | `view-facility` |
| `property-management` | `tenantexitnotice` | Exit notices | `view-lease` |
| `access-management` | `companyuser` | Staff | `view-company-user` |
| `access-management` | `role` | Roles | `view-role` |
| `access-management` | `propertyteam` | Property teams | `view-property-team` |

### Response `200`

Wrapped in `data`. Resources with no hits are **omitted**.

```json
{
  "data": {
    "module": "property-management",
    "total": 2,
    "resources": [
      {
        "key": "lease",
        "label": "Leases",
        "count": 2,
        "items": [
          {
            "resource": "lease",
            "id": 9298,
            "title": "Lease 9298 – Simba Drilling Company",
            "subtitle": "Nyaku House · Billed quarterly · Active",
            "created_at": "2026-12-04T10:00:00.000000Z"
          }
        ]
      }
    ]
  }
}
```

- `items[].resource` is the **page key** for the frontend route map: use it with `id` to open the
  record. For payment vouchers it is `supplierpaymentvoucher` or `landlordpaymentvoucher` (tenant
  vouchers are excluded from the search).
- **No URLs are returned.**

### Errors

- `422` on validation: `q` shorter than 2 characters, an unknown `module`, an unknown `resources`
  key, `limit` above 10, or a bad date range.
- `401` / `403` from the usual auth and company-access middleware.

Example:

`GET /api/v1/app/12/search?q=simba&module=property-management&resources[]=lease&resources[]=facilityinvoice&limit=5`

## Resources for a module

`GET /api/v1/app/{company}/search/resources?module=property-management`

Returns the resources the caller may search in a module, in config order, for the refine
multiselect. No permission is needed: the list contains only what the caller may view.

```json
{ "data": [ { "key": "lease", "label": "Leases" }, { "key": "facilityinvoice", "label": "Invoices" } ] }
```

- `module` is required and must be `property-management` or `access-management`.
- `422` on a missing or unknown `module`.
