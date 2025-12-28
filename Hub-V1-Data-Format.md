# Hub v1 Data Format

## Overview

Hub v1 uses a different communication protocol and data format compared to v2/v3 hubs. It sends JSON-encoded data.


## Network Communication

### Domain Pattern
- **Data submission**: `[MAC].sensornet.info`
- **Key checking**: `[MAC].keys.sensornet.info`

**Example:**
- `aa.bb.cc.dddddd.sensornet.info`
- `aa.bb.cc.dddddd.keys.sensornet.info`

*Note: v2/v3 hubs use `[MAC].[h2/h3].sensornet.info` pattern*

### User Agent
```
Energyhive Hub/v1.0.1
```


## Endpoints

### 1. Data Submission: `POST /recjson`

**Content-Type:** `application/x-www-form-urlencoded`

**Request Body Format:**
```
json=[MAC]|[TIMESTAMP]|[VERSION]|[JSON_DATA]|[HASH]
```

**Example:**
```
json=AABBCCDDDDDD|694851F9|v1.0.1|{"data":[[610965,"mA","E1",33314,0,0,65535]]}|39ef0bdc14b52df375b79555f059b52f
```

**Field Breakdown:**

| Position | Field            | Example                            | Description                              |
|----------|------------------|------------------------------------|------------------------------------------|
| 0        | MAC Address      | `AABBCCDDDDDD`                     | Hub's MAC address (reversed from domain) |
| 1        | Timestamp        | `694851F9`                         | Hexadecimal timestamp                    |
| 2        | Firmware Version | `v1.0.1`                           | Hub firmware version                     |
| 3        | JSON Data        | `{"data":[[...]]}`                 | Sensor readings in JSON format           |
| 4        | Hash             | `39ef0bdc14b52df375b79555f059b52f` | MD5 hash for verification                |

**JSON Data Structure:**
```json
{
  "data": [
    [
      610965,      // Position 0: Unknown (sensor ID or timestamp?)
      "mA",        // Position 1: Unit (milliamps)
      "E1",        // Position 2: Sensor port identifier
      33314,       // Position 3: Current reading in milliamps
      0,           // Position 4: Unknown
      0,           // Position 5: Unknown
      65535        // Position 6: Unknown (possibly max value or status?)
    ]
  ]
}
```

**Key Field:**
- **Position 3**: Current reading in **milliamps** (mA)

**Expected Response:**
```
success
```

**Frequency:** Every ~6 seconds (but depends on clamp sensor setting)


### 2. Key Checking: `GET /check_key.html`

**Query Parameters:**
- `p` - Sensor port (e.g., `E1`)
- `ts` - Timestamp (e.g., `00000000`)
- `h` - Hash (e.g., `e660718d35a6adb36ca2a6440035af02`)

**Example Request:**
```
GET /check_key.html?p=E1&ts=00000000&h=e660718d35a6adb36ca2a6440035af02
```

**Expected Response:**
```
success
```

**Purpose:** Authentication/validation check

**Frequency:** Periodic (less frequent than data submission)


## Key Differences from v2/v3

| Aspect             | Hub v1                              | Hub v2                         | Hub v3 |
|--------------------|-------------------------------------|--------------------------------|--------------------------------|
| **Endpoint**       | `/recjson`                          | `/h2`                          | `/h3`                          |
| **Content-Type**   | `application/x-www-form-urlencoded` | `application/eh-data`          | `application/eh-data`          |
| **Data Format**    | `json=` prefixed, URL-encoded       | Pipe-delimited, raw            | Pipe-delimited, raw            |
| **Unit**           | Milliamps.                          | Milliamps                      | Watts                          |
| **Domain Pattern** | `[MAC].sensornet.info`              | `[MAC].[h2].sensornet.info`    | `[MAC].[h3].sensornet.info`    |
| **Response**       | `success`                           | Doesn't validate               | Doesn't validate               |
| **Data Structure** | JSON array                          | Pipe-delimited string          | Pipe-delimited string          |
