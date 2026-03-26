## Overview

The Device Identification API predicts the vendor of IoT devices using network metadata. It runs a fine-tuned LLaMA 3.1 8B model on Modal serverless GPUs that scale to zero when idle.

The API is integrated into IoT Inspector via `device_id_api_thread.py`. When Inspector discovers a new device on the network, it sends whatever metadata it has (OUI, DHCP hostname, user agent, etc.) to the API and gets back a vendor prediction with an explanation.

You can call the API multiple times for the same device as new evidence becomes available (e.g., OUI first, then DHCP, then hostnames). Results are cached per unique input.

## Endpoint

```
POST https://rameen-mahmood--dev-id-predict.modal.run
```

## Authentication

All requests need an `x-api-key` header:

```
x-api-key: momo
```

The key can also be set via the `API_KEY` environment variable in Inspector. Defaults to `momo` if not set.

## Request Format

```json
{
  "fields": {
    "OUI": "Amazon Technologies Inc.",
    "DHCP Hostname": "echo-dot-1234.local",
    "User Agent": "AlexaMediaPlayer/3.0",
    "Remote Hostnames": "alexa.amazon.com, device-metrics-us.amazon.com",
    "Netdisco Info": "Smart speaker",
    "User Label": "echo",
    "mDNS Info": "",
    "SSDP Info": "",
    "Talks to Ads": false
  },
  "prolific_id": "optional-study-id",
  "mac_address": "AA:BB:CC:DD:EE:FF"
}
```

All fields are optional. Send whatever you have. The more fields you include, the better the prediction.

Both Title Case (`"DHCP Hostname"`) and snake_case (`"dhcp_hostname"`) field names are accepted.

## Response Format

```json
{
  "vendor": "Amazon",
  "explanation": "The device is a smart speaker with voice control, developed by Amazon.",
  "source": "llm",
  "prolific_id": "optional-study-id",
  "mac_address": "AA:BB:CC:DD:EE:FF"
}
```

The `source` field tells you where the prediction came from:
- `llm` - The fine-tuned LLaMA model
- `fingerbank` - Fallback to Fingerbank API when the LLM fails or returns unknown
- `none` - Both the LLM and Fingerbank failed

## Field Reference

| Field | Type | Description |
|-------|------|-------------|
| OUI | string | Organizationally Unique Identifier from the device MAC address |
| DHCP Hostname | string | Hostname advertised via DHCP |
| User Agent | string | User agent string observed in network traffic |
| Remote Hostnames | string | Comma-separated list of external domains contacted by the device |
| mDNS Info | string | Multicast DNS data broadcast by the device |
| SSDP Info | string | Simple Service Discovery Protocol response |
| Netdisco Info | string | Additional discovery info (e.g., UPnP, SNMP) |
| User Label | string | User-provided label for the device |
| Talks to Ads | boolean | Whether the device contacts known ad/analytics domains |

## Example

```bash
curl -s -X POST https://rameen-mahmood--dev-id-predict.modal.run -H "Content-Type: application/json" -H "x-api-key: momo" -d '{"fields":{"OUI":"Apple, Inc.","DHCP Hostname":"iPhone","Remote Hostnames":"apple.com, icloud.com","User Agent":"Mozilla/5.0 (iPhone; CPU iPhone OS 16_0)","Talks to Ads":true}}' | python3 -m json.tool
```

Response:

```json
{
  "vendor": "Apple",
  "explanation": "The device is an Apple device, as indicated by the user agent and the OUI. The device is likely an Apple iPhone, given the user agent and the OUI.",
  "source": "llm"
}
```

## How It Works

1. Inspector collects network metadata for each device (OUI, DHCP hostname, user agent, remote hostnames, etc.)
2. `device_id_api_thread.py` sends the metadata to the prediction endpoint
3. The API runs the fine-tuned LLaMA 3.1 8B model to predict the vendor and generate an explanation
4. If the LLM returns unknown or fails, it falls back to the Fingerbank API
5. Results are cached per unique `(metadata, hostnames, mac)` tuple so duplicate calls are free

## Infrastructure

- Hosted on [Modal](https://modal.com) serverless GPUs (NVIDIA A10G)
- Scales to zero when idle, so no cost when not in use
- Cold start takes ~50s (GPU needs to load the model)
- Warm requests take ~1.5s
- Rate limited to 500 requests per hour per IP
- Deployment code is in [dev-id/deployment/modal](https://github.com/Rameen-Mahmood/dev-id/tree/main/deployment/modal)

## Notes

- Send whatever fields you have. Even just an OUI or DHCP hostname can produce a prediction.
- The API handles both Title Case and snake_case field names so you don't need to worry about formatting.
- Identical requests are cached in Inspector so calling multiple times for the same device is fine.
