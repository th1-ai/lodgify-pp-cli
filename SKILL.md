---
name: pp-lodgify
description: "Printing Press CLI for Lodgify. CLI for lodgify"
author: "DigiGrowthAgency"
license: "Apache-2.0"
argument-hint: "<command> [args] | install cli|mcp"
allowed-tools: "Read Bash"
metadata:
  openclaw:
    requires:
      bins:
        - lodgify-pp-cli
---

# Lodgify — Printing Press CLI

## Prerequisites: Install the CLI

This skill drives the `lodgify-pp-cli` binary. **You must verify the CLI is installed before invoking any command from this skill.** If it is missing, install it first:

1. Install via the Printing Press installer. It defaults binaries to `$HOME/.local/bin` on macOS/Linux and `%LOCALAPPDATA%\Programs\PrintingPress\bin` on Windows:
   ```bash
   npx -y @mvanhorn/printing-press-library install lodgify --cli-only
   ```
2. Verify: `lodgify-pp-cli --version`
3. Ensure the reported install directory is on `$PATH` for the agent/runtime that will invoke this skill.

If the `npx` install fails before this CLI has a public-library category, install Node or use the category-specific Go fallback after publish.

If `--version` reports "command not found" after install, the runtime cannot see the binary directory on `$PATH`. Do not proceed with skill commands until verification succeeds.

CLI for lodgify

## Command Reference

**availability** — Availability information for properties and room types

- `lodgify-pp-cli availability get-by-property` — Retrieves availability information for all room types within a specific property for a given date range
- `lodgify-pp-cli availability get-by-room-type` — Retrieves availability information for a specific room type within a property for a given date range
- `lodgify-pp-cli availability list` — Retrieves availability information for all properties and room types associated with the authenticated user for a given
- `lodgify-pp-cli availability set` — Updates the number of available units for a specific room type

**calendar** — Availability calendar (v2)

- `lodgify-pp-cli calendar get-by-property` — Retrieves availability calendar data for a specific property for a given date range
- `lodgify-pp-cli calendar get-by-room-type` — Retrieves availability calendar data for a specific room type within a property for a given date range
- `lodgify-pp-cli calendar get-by-user` — Retrieves availability calendar data for all properties associated with the authenticated user for a given date range

**channel** — Channel inventory mapping for OTAs

- `lodgify-pp-cli channel` — Retrieve Channel Inventory Mapping. Returns the Inventory Synchronization Feed used by OTAs and Channel Managers

**countries** — Country codes lookup

- `lodgify-pp-cli countries get` — Returns a country by given his code
- `lodgify-pp-cli countries list` — Returns a list of all the available countries

**currencies** — Currency codes lookup

- `lodgify-pp-cli currencies get` — Returns the currency with the given code
- `lodgify-pp-cli currencies list` — Returns a list of available currencies in Lodgify

**messaging** — Messaging threads

- `lodgify-pp-cli messaging <threadGuid>` — Retrieve a message thread with the specified Id

**properties** — Properties and their rooms, payments, addons, and rates

- `lodgify-pp-cli properties get` — Get the basic info for a given property
- `lodgify-pp-cli properties get-room` — Returns details for a given room in a property
- `lodgify-pp-cli properties get-v2` — Get the basic info for a given property
- `lodgify-pp-cli properties list` — Returns the list of completed properties for a given user
- `lodgify-pp-cli properties list-addons` — Returns a list of available addons for the given property
- `lodgify-pp-cli properties list-deleted` — Returns a paged list of all deleted properties since some date
- `lodgify-pp-cli properties list-payments` — Returns a list of available payments for a given property
- `lodgify-pp-cli properties list-rooms-v2` — Returns all the roomtypes available for a given property
- `lodgify-pp-cli properties list-v2` — Returns a paged list of all properties

**quote** — Booking quote calculation

- `lodgify-pp-cli quote get` — Calculates a quote for a specific property and stay period
- `lodgify-pp-cli quote get-v2` — Gets a quote for a property

**rates** — Nightly rates and rate settings

- `lodgify-pp-cli rates calendar` — Returns simplified nightly rates calendar for rental, requested by houseId and roomTypeId
- `lodgify-pp-cli rates calendar-v2` — Returns nightly rates calendar for rental, requested by houseId and roomTypeId
- `lodgify-pp-cli rates settings` — Returns rate settings for the houseId
- `lodgify-pp-cli rates update` — Sets the rates for given property and room type

**reservation** — Bookings and enquiries (v1 reservation endpoints)

- `lodgify-pp-cli reservation add-booking-messages` — Add one or more messages for a specific booking
- `lodgify-pp-cli reservation add-enquiry-messages` — Add one or more messages for a specific enquiry
- `lodgify-pp-cli reservation batch-delete` — Performs a batch deletion of bookings and enquiries
- `lodgify-pp-cli reservation batch-not-replied` — Performs a batch mark as not replied for a collection of bookings and enquiries
- `lodgify-pp-cli reservation batch-replied` — Performs a batch mark as replied for a collection of bookings and enquiries
- `lodgify-pp-cli reservation book` — Changes the status of a booking to Booked
- `lodgify-pp-cli reservation checkin` — Sets the check-in time for a booking
- `lodgify-pp-cli reservation checkout` — Sets the check-out time for a booking
- `lodgify-pp-cli reservation create-booking` — Creates a new booking in the system
- `lodgify-pp-cli reservation create-callmeback` — Creates a new CallMeBack Request
- `lodgify-pp-cli reservation create-enquiry` — Creates a new general enquiry in the system
- `lodgify-pp-cli reservation create-payment-link` — Generates a payment link for the booking
- `lodgify-pp-cli reservation create-quote` — Creates a new Quote for a specific booking
- `lodgify-pp-cli reservation decline-booking` — Declines a booking, changing its status to Declined
- `lodgify-pp-cli reservation decline-enquiry` — Declines an enquiry, changing its status to Declined
- `lodgify-pp-cli reservation delete-booking` — Moves a booking to the trash
- `lodgify-pp-cli reservation delete-enquiry` — Moves an enquiry to the trash
- `lodgify-pp-cli reservation get-booking` — Retrieves the full details of a specific booking
- `lodgify-pp-cli reservation get-enquiry` — Retrieves the full details of a specific enquiry
- `lodgify-pp-cli reservation get-payment-link` — Retrieves the payment link URL for a booking's quote
- `lodgify-pp-cli reservation get-quote` — Retrieves the quote details associated with a booking
- `lodgify-pp-cli reservation list-inbox` — Retrieves a paginated list of bookings and enquiries from the inbox, with optional filtering
- `lodgify-pp-cli reservation mark-booking-not-replied` — Marks a booking as not replied
- `lodgify-pp-cli reservation mark-booking-replied` — Marks a booking as replied
- `lodgify-pp-cli reservation mark-enquiry-not-replied` — Marks an enquiry as not replied
- `lodgify-pp-cli reservation mark-enquiry-replied` — Marks an enquiry as replied
- `lodgify-pp-cli reservation not-read` — Retrieves the total count of unread bookings and enquiries
- `lodgify-pp-cli reservation recover-booking` — Restores a booking that was previously moved to the trash
- `lodgify-pp-cli reservation recover-enquiry` — Restores an Enquiry that was previously moved to the trash
- `lodgify-pp-cli reservation reopen-booking` — Reopens a Booking, changing its status to Open
- `lodgify-pp-cli reservation reopen-enquiry` — Reopens an enquiry, changing its status to Open
- `lodgify-pp-cli reservation request-payment` — Requests a payment for the specified booking
- `lodgify-pp-cli reservation tentative` — Changes the status of a booking to Tentative
- `lodgify-pp-cli reservation update-booking` — Updates an existing Booking with the provided details

**reservations** — Reservation operations (v2 endpoints)

- `lodgify-pp-cli reservations checkin` — Checkin a booking at the specified time
- `lodgify-pp-cli reservations checkout` — Checkout a booking at the specified time
- `lodgify-pp-cli reservations create-payment-link` — Create a payment link for a booking
- `lodgify-pp-cli reservations get-booking` — Get a booking by id
- `lodgify-pp-cli reservations get-external-bookings` — Get the list of external bookings belonging to the specified Id
- `lodgify-pp-cli reservations get-payment-link` — Retrieve the next payment link for a Booking
- `lodgify-pp-cli reservations list-bookings` — Retrieve a list of bookings matching the query parameters
- `lodgify-pp-cli reservations update-key-codes` — Updates the access key codes of rooms belonging to a given booking

**webhooks** — Webhook subscriptions

- `lodgify-pp-cli webhooks list` — User's webhooks
- `lodgify-pp-cli webhooks subscribe` — Subscribes to a Lodgify webhook
- `lodgify-pp-cli webhooks unsubscribe` — Unsubscribes from a Lodgify webhook


### Finding the right command

When you know what you want to do but not which command does it, ask the CLI directly:

```bash
lodgify-pp-cli which "<capability in your own words>"
```

`which` resolves a natural-language capability query to the best matching command from this CLI's curated feature index. Exit code `0` means at least one match; exit code `2` means no confident match — fall back to `--help` or use a narrower query.

## Auth Setup
Run `lodgify-pp-cli auth setup` to print the URL and steps for getting a key (add `--launch` to open the URL). Then set:

```bash
export LODGIFY_API_KEY="<your-key>"
```

Or persist it in `~/.config/lodgify-pp-cli/config.toml`.

Run `lodgify-pp-cli doctor` to verify setup.

## Agent Mode

Add `--agent` to any command. Expands to: `--json --compact --no-input --no-color --yes`.

- **Pipeable** — JSON on stdout, errors on stderr
- **Filterable** — `--select` keeps a subset of fields. Dotted paths descend into nested structures; arrays traverse element-wise. Critical for keeping context small on verbose APIs:

  ```bash
  lodgify-pp-cli availability list --agent --select id,name,status
  ```
- **Previewable** — `--dry-run` shows the request without sending
- **Offline-friendly** — sync/search commands can use the local SQLite store when available
- **Non-interactive** — never prompts, every input is a flag
- **Explicit retries** — use `--idempotent` only when an already-existing create should count as success, and `--ignore-missing` only when a missing delete target should count as success

### Response envelope

Commands that read from the local store or the API wrap output in a provenance envelope:

```json
{
  "meta": {"source": "live" | "local", "synced_at": "...", "reason": "..."},
  "results": <data>
}
```

Parse `.results` for data and `.meta.source` to know whether it's live or local. A human-readable `N results (live)` summary is printed to stderr only when stdout is a terminal AND no machine-format flag (`--json`, `--csv`, `--compact`, `--quiet`, `--plain`, `--select`) is set — piped/agent consumers and explicit-format runs get pure JSON on stdout.

## Agent Feedback

When you (or the agent) notice something off about this CLI, record it:

```
lodgify-pp-cli feedback "the --since flag is inclusive but docs say exclusive"
lodgify-pp-cli feedback --stdin < notes.txt
lodgify-pp-cli feedback list --json --limit 10
```

Entries are stored locally at `~/.local/share/lodgify-pp-cli/feedback.jsonl`. They are never POSTed unless `LODGIFY_FEEDBACK_ENDPOINT` is set AND either `--send` is passed or `LODGIFY_FEEDBACK_AUTO_SEND=true`. Default behavior is local-only.

Write what *surprised* you, not a bug report. Short, specific, one line: that is the part that compounds.

## Output Delivery

Every command accepts `--deliver <sink>`. The output goes to the named sink in addition to (or instead of) stdout, so agents can route command results without hand-piping. Three sinks are supported:

| Sink | Effect |
|------|--------|
| `stdout` | Default; write to stdout only |
| `file:<path>` | Atomically write output to `<path>` (tmp + rename) |
| `webhook:<url>` | POST the output body to the URL (`application/json` or `application/x-ndjson` when `--compact`) |

Unknown schemes are refused with a structured error naming the supported set. Webhook failures return non-zero and log the URL + HTTP status on stderr.

## Named Profiles

A profile is a saved set of flag values, reused across invocations. Use it when a scheduled agent calls the same command every run with the same configuration - HeyGen's "Beacon" pattern.

```
lodgify-pp-cli profile save briefing --json
lodgify-pp-cli --profile briefing availability list
lodgify-pp-cli profile list --json
lodgify-pp-cli profile show briefing
lodgify-pp-cli profile delete briefing --yes
```

Explicit flags always win over profile values; profile values win over defaults. `agent-context` lists all available profiles under `available_profiles` so introspecting agents discover them at runtime.

## Exit Codes

| Code | Meaning |
|------|---------|
| 0 | Success |
| 2 | Usage error (wrong arguments) |
| 3 | Resource not found |
| 4 | Authentication required |
| 5 | API error (upstream issue) |
| 7 | Rate limited (wait and retry) |
| 10 | Config error |

## Argument Parsing

Parse `$ARGUMENTS`:

1. **Empty, `help`, or `--help`** → show `lodgify-pp-cli --help` output
2. **Starts with `install`** → ends with `mcp` → MCP installation; otherwise → see Prerequisites above
3. **Anything else** → Direct Use (execute as CLI command with `--agent`)

## MCP Server Installation

Install the MCP binary from this CLI's published public-library entry or pre-built release, then register it:

```bash
claude mcp add lodgify-pp-mcp -- lodgify-pp-mcp
```

Verify: `claude mcp list`

## Direct Use

1. Check if installed: `which lodgify-pp-cli`
   If not found, offer to install (see Prerequisites at the top of this skill).
2. Match the user query to the best command from the Unique Capabilities and Command Reference above.
3. Execute with the `--agent` flag:
   ```bash
   lodgify-pp-cli <command> [subcommand] [args] --agent
   ```
4. If ambiguous, drill into subcommand help: `lodgify-pp-cli <command> --help`.
