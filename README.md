# Unified Transaction History API

This API provides a unified timeline of all crypto activities in a single feed. It supports filtering and fetching sends, trades (buy/sell), cash on-ramps/off-ramps, peer-to-peer requests, and on-chain receives.

**Endpoint:** `GET /api/v1/payment-transactions/send/history/`  
**Authentication:** Required (`Bearer <Token>`)

---

## Query Parameters (Filters)

You can pass the following query parameters in the URL to filter the transaction history.

| Parameter | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `activity` | `string` | `"all"` | Filters by the type of transaction. Options: `all`, `send`, `trade`, `ramp` (or `cash_onramp`), `offramp` (or `cash_offramp`), `request`, `receive`. |
| `limit` | `int` | `50` | Number of records to return. Maximum allowed is `200`. |
| `scope` | `string` | `"all"` | Direction of the transaction. Options: `all`, `sent`, `received`. |
| `startDate` | `datetime`| - | Filter transactions created on or after this date. Expected in ISO format (e.g., `2026-07-01T00:00:00Z`). |
| `endDate` | `datetime`| - | Filter transactions created on or before this date. Expected in ISO format. |
| `type` / `sendType` | `string` | - | Applies to `send` activity. Filters by internal or external transfers. Options: `internal`, `external`. |
| `status` / `sendStatus`| `string` | - | Applies to `send` activity. Options: `PENDING`, `SUCCESS`, `FAILED`. |
| `tradeSide` | `string` | - | Applies to `trade` activity. Filters by trade direction. Options: `buy`, `sell`. |
| `rampStatus` | `string` | - | Status filter for cash on-ramp transactions. |
| `requestStatus`| `string` | - | Status filter for peer-to-peer crypto requests. Options: `PENDING`, `FULFILLED`, `DECLINED`, `CANCELLED`, `EXPIRED`. |
| `receiveStatus`| `string` | - | Status filter for on-chain receive transactions. Options: `PENDING`, `COMPLETED`, `FAILED`. |

---

## Full Examples (cURL)

Below are practical cURL examples demonstrating how to use these filters. Replace `<YOUR_ACCESS_TOKEN>` with a valid JWT.

### 1. Fetch All Recent Activity
Fetches a mixed timeline of all recent activities (limit 20).

```bash
curl -X GET "https://pa-fastapi.payairo.com/api/v1/payment-transactions/send/history/?activity=all&limit=20" \
     -H "Authorization: Bearer <YOUR_ACCESS_TOKEN>" \
     -H "Content-Type: application/json"
```

### 2. Fetch Only "Trade" Transactions (Buy/Sell)
Fetches only buy/sell trading activities.

```bash
curl -X GET "https://pa-fastapi.payairo.com/api/v1/payment-transactions/send/history/?activity=trade" \
     -H "Authorization: Bearer <YOUR_ACCESS_TOKEN>" \
     -H "Content-Type: application/json"
```

To filter specifically by **buy** orders within a specific date range:

```bash
curl -X GET "https://pa-fastapi.payairo.com/api/v1/payment-transactions/send/history/?activity=trade&tradeSide=buy&startDate=2026-07-01T00:00:00Z&endDate=2026-07-31T23:59:59Z" \
     -H "Authorization: Bearer <YOUR_ACCESS_TOKEN>" \
     -H "Content-Type: application/json"
```

### 3. Fetch Sent Crypto Transfers
Fetches crypto transfers that the authenticated user has sent.

```bash
curl -X GET "https://pa-fastapi.payairo.com/api/v1/payment-transactions/send/history/?activity=send&scope=sent" \
     -H "Authorization: Bearer <YOUR_ACCESS_TOKEN>" \
     -H "Content-Type: application/json"
```

### 4. Fetch Failed Send Transactions
Useful for finding transfers that did not succeed.

```bash
curl -X GET "https://pa-fastapi.payairo.com/api/v1/payment-transactions/send/history/?activity=send&status=FAILED" \
     -H "Authorization: Bearer <YOUR_ACCESS_TOKEN>" \
     -H "Content-Type: application/json"
```

### 5. Fetch Pending Peer-to-Peer Requests
Fetches crypto requests that are currently pending.

```bash
curl -X GET "https://pa-fastapi.payairo.com/api/v1/payment-transactions/send/history/?activity=request&requestStatus=PENDING" \
     -H "Authorization: Bearer <YOUR_ACCESS_TOKEN>" \
     -H "Content-Type: application/json"
```

### 6. Fetch Completed On-Chain Receives
Fetches external crypto deposits that have been successfully completed.

```bash
curl -X GET "https://pa-fastapi.payairo.com/api/v1/payment-transactions/send/history/?activity=receive&receiveStatus=COMPLETED" \
     -H "Authorization: Bearer <YOUR_ACCESS_TOKEN>" \
     -H "Content-Type: application/json"
```
