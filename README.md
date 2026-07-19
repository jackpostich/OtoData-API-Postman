# Otodata Nee-Vo API — Postman Collection

A ready-to-use [Postman](https://www.postman.com/) collection for the **Otodata Nee-Vo API** (v29), used to integrate data from Otodata Remote Tank Level Monitors (RTLM) into third-party applications.

## Contents

| File | Description |
|---|---|
| `Otodata_Nee-Vo_API.postman_collection.json` | Postman Collection (v2.1 format) covering all 18 documented endpoints |

The collection was built from Otodata's official Nee-Vo API documentation (v29, modified 2026-04-24), available from Otodata.

## Getting Started

1. **Import the collection** — In Postman: *File → Import* and select `Otodata_Nee-Vo_API.postman_collection.json`.
2. **Set your API key** — Open the collection's *Variables* tab and set `apiKey`. Keys are generated/managed on the Nee-Vo portal: <https://neevo.otodata.ca/#/integrations/apikey>. If you're an integrator without portal access, request the key from your client.
3. **Send a test request** — `Devices → GetSampleDevice` requires no API key and returns a dummy device, so it's a good first connectivity check.

### Collection variables

| Variable | Default | Description |
|---|---|---|
| `baseUrl` | `https://telematics.otodatanetwork.com:4431/v1.0/DataService.svc` | API server (see [Servers](#servers) for alternates) |
| `apiKey` | `YOUR_API_KEY_HERE` | Your Nee-Vo API key |
| `deviceId` | `123456` | Otodata module serial number used by device-scoped requests |

## Authentication

Every request (except `GetSampleDevice`) requires the API key, provided one of two ways:

1. **HTTP header** (how this collection is configured, at the collection level):
   `Authorization: Bearer API_KEY`
2. **URL query parameter** — each request also includes a disabled `k={{apiKey}}` query param; enable it if you prefer this method.

HTTPS is required. The API's default output is XML; all requests in this collection send `Accept: application/json; charset=utf-8` to get JSON, plus `Accept-Encoding: gzip` (recommended by Otodata to reduce bandwidth).

## Servers

The service is hosted on two physical servers, each with redundant connectivity:

| | URLs |
|---|---|
| **Primary** | `https://neevo.otodata.ca/public/api/v1/DataService.svc` <br> `https://telematics.otodatanetwork.com:4431/v1.0/DataService.svc` |
| **Secondary** | `https://neevo2.otodata.ca/public/api/v1/DataService.svc` <br> `https://telematics02.otodatanetwork.com:4431/v1.0/DataService.svc` |

Switch servers by changing the `baseUrl` collection variable.

## Endpoints

### Devices
| Request | Method | Path | Description |
|---|---|---|---|
| GetDevices | GET | `/devices` | List all modules (optional `lastDateUtc` filter) |
| GetDevice | GET | `/devices/{id}` | Get a single module |
| GetSampleDevice | GET | `/devices/sample` | Get a dummy module (no auth required) |
| GetDeviceWarranties | GET | `/devices/{id}/warranties` | List a module's warranties, newest first |
| UpdateDevice | POST | `/devices/{id}` | Modify a module (`DeviceUpdate` body) |
| ResetDevice | POST | `/devices/{id}/reset` | ⚠️ Clear all customer data for a device (supports property exclusions) |

### Dispatch
| Request | Method | Path | Description |
|---|---|---|---|
| CreateDispatch | POST | `/devices/{id}/createdispatch` | Create a dispatch (may push-notify Nee-Vo app users) |
| CancelDispatch | POST | `/devices/{id}/canceldispatch` | Cancel a dispatch |

### Tank Levels
| Request | Method | Path | Description |
|---|---|---|---|
| GetTankLevels | GET | `/tanklevels` | Historical readings for all company modules (paged, 10,000/page) |
| GetDeviceTankLevels | GET | `/devices/{id}/tanklevels` | Historical readings for one module |

### Reports
| Request | Method | Path | Description |
|---|---|---|---|
| DownloadReport | GET | `/downloadReport` | Summary report as Excel (default), CSV, or SuburbanSoftware |

### Return Requests
| Request | Method | Path | Description |
|---|---|---|---|
| GetReturnRequests | GET | `/returnRequests` | List return requests (`isOpen` required) |
| GetReturnRequest | GET | `/returnRequests/{id}` | Get one return request and its items |
| UpdateReturnRequest | POST | `/returnRequests/{id}` | Update a return request's comment |

### RMAs
| Request | Method | Path | Description |
|---|---|---|---|
| GetRmas | GET | `/rmas` | List RMAs (`isOpen` required) |
| GetRma | GET | `/rmas/{id}` | Get one RMA and its items |
| UpdateRmaItem | POST | `/rmaItems/{rmaId}/devices/{deviceId}` | Update an RMA item (reconciliation, comment) |

### Gas Meters
| Request | Method | Path | Description |
|---|---|---|---|
| GetGasMeters | GET | `/meters` | Historical readings for modules with gas meter sensors |

Full model definitions (`Device`, `DeviceUpdate`, `TankLevels`, `ReturnRequest`, `Rma`, `GasMeters`, etc.) and value enumerations (`SensorTrouble`, `Status`, `TankFormType`, `Product`, `ValueType`, warranty/RMA statuses) are in Otodata's official documentation. Each Postman request's description carries its parameters, error responses, and relevant notes.

## Notes & Known Limitations

- **Activation Code is not available via this API.** The 9-character alphanumeric code that end users enter into the Nee-Vo mobile app is only visible on the Nee-Vo web portal device page (`https://neevo.otodata.ca/#/devices/{id}`), which also has a *Send* button to email it to the customer. The public API's `Device` model does not expose it. If programmatic access is needed, request the field from Otodata — the API gains new fields regularly.
- **CreateDispatch method discrepancy.** The official documentation lists the method as GET, but its own example uses POST. This collection uses POST (consistent with CancelDispatch), with a note in the request description.
- **Web portal deep link.** Any module's configuration page: `https://neevo.otodata.ca/#/devices/{id}` where `{id}` is the module serial number.

## Security

Never commit a real API key. The `apiKey` collection variable ships with a placeholder — set your actual key as a [Postman environment](https://learning.postman.com/docs/sending-requests/variables/managing-environments/) or vault value rather than editing the collection file, so it stays out of version control.
