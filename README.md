# TA-ollama: Splunk Add-on for Ollama

by Rod Soto

**Version 0.1.6. Tested on Splunk Enterprise 10 (10.6.2) and with the Splunk Cloud AppInspect checks (0 failures).**

TA-ollama brings Ollama server logs, prompts, responses and API telemetry into Splunk, with field mappings for the CIM Web data model.

## Compatibility (v0.1.6)

| Platform | Status |
|---|---|
| **Splunk Enterprise 10** | **Tested on 10.6.2**: install, upgrade from v0.1.5, HEC `/event` and `/raw`, file monitoring, field extraction and masking |
| **Splunk Cloud Platform** | **Tested with Splunk AppInspect 4.4.1 Cloud checks** (`cloud`, `private_victoria`, `victoria`): 0 errors, 0 failures |
| Ollama | Server logs from 0.40.22 on macOS; earlier releases tested with 0.13.1 |

Splunk Cloud results come from AppInspect, the tool Splunk uses to vet apps, not from a live Cloud stack.
On Splunk Cloud, collect `ollama:server` logs with a forwarder on the Ollama host, or send data over HEC.

<img width="1793" height="823" alt="Screenshot 2025-12-05 at 2 11 19 PM" src="https://github.com/user-attachments/assets/320ae4e9-d670-4185-b9c3-80ee89ca56a7" />

<img width="1272" height="442" alt="cimv51" src="https://github.com/user-attachments/assets/c8d98c64-9825-4eeb-bbb6-0c21ae663a60" />

<img width="1810" height="513" alt="Screenshot 2025-12-05 at 2 19 29 PM" src="https://github.com/user-attachments/assets/003d3be6-cc88-46a5-93e8-1dde8fdb14bf" />

## Data sources

| Sourcetype | Data | Collected by | Eventtype |
|---|---|---|---|
| `ollama:server` | HTTP access lines (GIN) | File monitor | `ollama_server` (tag `web`) |
| `ollama:server` | Other server messages | File monitor | `ollama_server_log` |
| `ollama:prompts` | Prompts and responses (JSON) | HEC | `ollama_prompts` |
| `ollama:api` | API telemetry (JSON) | HEC | `ollama_api` |

## Installation

1. Download the add-on from [Splunkbase](https://splunkbase.splunk.com/app/8024) or [GitHub](https://github.com/rsfl/ta-ollama).
2. In Splunk Web, go to Apps > Manage Apps > Install app from file, then restart if asked.
3. Set up a file monitor for `ollama:server` (see Log locations). All inputs are disabled by default.
4. Optional: create a HEC token for `ollama:prompts` and `ollama:api`.

### Log locations

| OS | Path |
|---|---|
| Windows | `%LOCALAPPDATA%\Ollama\server.log` |
| macOS | `~/.ollama/logs/server.log` |
| Linux | journald by default; `/var/log/ollama/ollama.log` once file logging is set up |

Example `local/inputs.conf`:
```ini
[monitor:///var/log/ollama/ollama.log]
disabled = 0
index = main
sourcetype = ollama:server
```

### Sending prompts over HEC

```bash
curl -k https://<splunk-host>:8088/services/collector/event \
  -H "Authorization: Splunk <hec-token>" \
  -d '{"time": 1766239200, "sourcetype": "ollama:prompts", "event": {"model": "llama3", "prompt": "hello", "response": "Hi there"}}'
```

### Time zones and timestamps

- GIN access lines have no time zone. If the Ollama host is not in the same zone as Splunk, set `TZ` for `[ollama:server]` in `local/props.conf` on the forwarder or indexer. Otherwise access lines and other server messages from the same host will be hours apart.
- HEC `/event` uses the `time` value in the HEC envelope, not the one inside your JSON. The `/raw` endpoint reads `time` from the JSON.

## Prompts, responses and masking

- **Prompt and response text is indexed as sent and is searchable.** Limit access to the index if prompts may hold sensitive data.
- **Masking prompts is opt-in.** Copy the commented `SEDCMD-redact_prompts` line from `default/props.conf` into `local/props.conf` under `[ollama:prompts]`.
- **Credentials in `ollama:server` logs are masked before indexing:** bearer and basic credentials, API keys, tokens, passwords and secrets in common `key=value` and header formats, plus email addresses.

## Fields

| Events | Fields |
|---|---|
| HTTP access lines (CIM Web) | `src`, `dest`, `action`, `status`, `url`, `http_method`, `method`, `uri_path`, `uri_query`, `http_response_code`, `response_time`, `response_time_ms`, `duration` (seconds), `site`, `dest_port`, `transport`, `protocol`, `web_method`, `vendor_action`, `category` |
| All `ollama:server` events | `app`, `product`, `vendor_product`, `code_source` (for example `server.go:1332`, when logged) |
| `ollama:prompts`, `ollama:api` | Every JSON key you send, plus `model_name` for `ollama:api` |

Ollama does not log request or response sizes, user agent, referrer or content type, so the add-on does not set those fields.

## Example searches

```spl
`ollama_index` eventtype=ollama_server tag=web
| stats count by action, src, dest, http_method, status, uri_path, url, protocol
```
Slowest requests (response_time_ms and duration are numeric):
```spl
`ollama_index` eventtype=ollama_server
| sort - response_time_ms
| table _time src http_method uri_path uri_query status response_time_ms duration
```
Server messages that are not HTTP requests:
```spl
`ollama_index` eventtype=ollama_server_log
| stats count by code_source
```
Prompts and responses:
```spl
`ollama_index` eventtype=ollama_prompts
| table _time model prompt response
```
API telemetry:
```spl
`ollama_index` eventtype=ollama_api
| stats count by model
```
The `ollama_index` macro covers index=main and index=ollama. If your data is in another index, override the macro in local/macros.conf.

With the Splunk Common Information Model add-on installed:
```spl
| datamodel Web search
| search Web.vendor_product="Ollama API Server"
| rename Web.* as *
| stats count by _time src dest url http_method status
```

## Upgrading from v0.1.5

- `bytes_in`, `bytes_out`, `http_content_type`, `http_user_agent` and `http_referrer` were removed because they only held placeholder values. Update any search that uses them.
- `uri_path` no longer includes the query string. Use `uri_query`.
- Only HTTP access lines are tagged `web`. Use `eventtype=ollama_server_log` for other server messages.
- Prompt and masking changes apply to newly indexed data. Events indexed by v0.1.5 keep their old content.

See [CHANGELOG.md](TA-ollama-releasev1/CHANGELOG.md) for the full history.

## Linux file logging setup

<img width="1743" height="856" alt="Screenshot from 2025-11-15 20-45-05" src="https://github.com/user-attachments/assets/e02883c1-2340-44ce-a5a0-b46706fdde03" />

Ollama on Linux logs to journald by default, not to a file. Redirect it to a file so Splunk can monitor it. The files used here are in [linux_server_logging_examples](linux_server_logging_examples).

1. Create the log directory:
   ```bash
   sudo mkdir -p /var/log/ollama
   sudo chown ollama:ollama /var/log/ollama
   sudo chmod 755 /var/log/ollama
   ```
2. Run `sudo systemctl edit ollama` and add:
   ```ini
   [Service]
   StandardOutput=append:/var/log/ollama/ollama.log
   StandardError=append:/var/log/ollama/ollama.log
   ```
3. Apply and check:
   ```bash
   sudo systemctl daemon-reload
   sudo systemctl restart ollama
   sudo tail -f /var/log/ollama/ollama.log
   ```
   You should see access lines like this:
   ```
   [GIN] 2025/11/15 - 20:24:51 | 200 | 47.014µs | 127.0.0.1 | POST "/api/generate"
   ```
4. Set up log rotation in `/etc/logrotate.d/ollama`:
   ```
   /var/log/ollama/*.log {
       daily
       rotate 7
       compress
       delaycompress
       missingok
       notifempty
       copytruncate
   }
   ```
5. Add the monitor stanza shown under Log locations.

Keep the default log level. `OLLAMA_DEBUG=1` adds detail for troubleshooting and raises log volume.

## Requirements

- Splunk Enterprise or Splunk Cloud Platform (see Compatibility)
- Ollama server with GIN access logging, which is on by default
- HTTP Event Collector, for `ollama:prompts` and `ollama:api`

## License

MIT License. See LICENSE for details.

## Support

- Author: Rod Soto (rod@rodsoto.net)
- Issues: https://github.com/rsfl/ta-ollama/issues
