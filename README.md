# Lodgify CLI

CLI for lodgify

Created by [@PiersThackray](https://github.com/PiersThackray) (DigiGrowthAgency).

## Install

The recommended path installs both the `lodgify-pp-cli` binary and the `pp-lodgify` agent skill (Claude Code, Codex, Cursor, Gemini CLI, GitHub Copilot, and other agents supported by the upstream [`skills`](https://github.com/vercel-labs/skills) CLI) in one shot:

```bash
npx -y @mvanhorn/printing-press-library install lodgify
```

For CLI only (no skill):

```bash
npx -y @mvanhorn/printing-press-library install lodgify --cli-only
```

For skill only — installs the skill into the same agents as the default command above, but skips the CLI binary (use this to update or reinstall just the skill):

```bash
npx -y @mvanhorn/printing-press-library install lodgify --skill-only
```

To constrain the skill install to one or more specific agents (repeatable — agent names match the [`skills`](https://github.com/vercel-labs/skills) CLI):

```bash
npx -y @mvanhorn/printing-press-library install lodgify --agent claude-code
npx -y @mvanhorn/printing-press-library install lodgify --agent claude-code --agent codex
```

### Without Node

The generated install path is category-agnostic until this CLI is published. If `npx` is not available before publish, install Node or use the category-specific Go fallback from the public-library entry after publish.

### Pre-built binary

Download a pre-built binary for your platform from the [latest release](https://github.com/mvanhorn/printing-press-library/releases/tag/lodgify-current). On macOS, clear the Gatekeeper quarantine: `xattr -d com.apple.quarantine <binary>`. On Unix, mark it executable: `chmod +x <binary>`.

<!-- pp-hermes-install-anchor -->
## Install for Hermes

Install the CLI binary first. The installer writes binaries to a per-user managed bin directory by default: `$HOME/.local/bin` on macOS/Linux and `%LOCALAPPDATA%\Programs\PrintingPress\bin` on Windows.

```bash
npx -y @mvanhorn/printing-press-library install lodgify --cli-only
```

Then install the focused Hermes skill.

From the Hermes CLI:

```bash
hermes skills install mvanhorn/printing-press-library/cli-skills/pp-lodgify --force
```

Inside a Hermes chat session:

```bash
/skills install mvanhorn/printing-press-library/cli-skills/pp-lodgify --force
```

Restart the Hermes session or gateway if the newly installed skill is not visible immediately.

## Install for OpenClaw
Install both the CLI binary and the focused OpenClaw skill. The installer defaults binaries to a per-user bin directory (`$HOME/.local/bin` on macOS/Linux, `%LOCALAPPDATA%\Programs\PrintingPress\bin` on Windows):

```bash
npx -y @mvanhorn/printing-press-library install lodgify --agent openclaw
```

Restart the OpenClaw session or gateway if the newly installed skill is not visible immediately.

## Use with Claude Desktop

This CLI ships an [MCPB](https://github.com/modelcontextprotocol/mcpb) bundle — Claude Desktop's standard format for one-click MCP extension installs (no JSON config required).

To install:

1. Download the `.mcpb` for your platform from the [latest release](https://github.com/mvanhorn/printing-press-library/releases/tag/lodgify-current).
2. Double-click the `.mcpb` file. Claude Desktop opens and walks you through the install.
3. Fill in `LODGIFY_API_KEY` when Claude Desktop prompts you.

Requires Claude Desktop 1.0.0 or later. Pre-built bundles ship for macOS Apple Silicon (`darwin-arm64`) and Windows (`amd64`, `arm64`); for other platforms, use the manual config below.

<details>
<summary>Manual JSON config (advanced)</summary>

If you can't use the MCPB bundle (older Claude Desktop, unsupported platform), install the MCP binary and configure it manually.


Install the MCP binary from this CLI's published public-library entry or pre-built release.

Add to your Claude Desktop config (`~/Library/Application Support/Claude/claude_desktop_config.json`):

```json
{
  "mcpServers": {
    "lodgify": {
      "command": "lodgify-pp-mcp",
      "env": {
        "LODGIFY_API_KEY": "<your-key>"
      }
    }
  }
}
```

</details>

## Quick Start

### 1. Install

See [Install](#install) above.

### 2. Set Up Credentials

Get your API key from your API provider's developer portal. The key typically looks like a long alphanumeric string.

```bash
export LODGIFY_API_KEY="<paste-your-key>"
```

You can also persist this in your config file at `~/.config/lodgify-pp-cli/config.toml`.

### 3. Verify Setup

```bash
lodgify-pp-cli doctor
```

This checks your configuration and credentials.

### 4. Try Your First Command

```bash
lodgify-pp-cli availability list
```

## Usage

Run `lodgify-pp-cli --help` for the full command reference and flag list.

## Commands

### availability

Availability information for properties and room types

- **`lodgify-pp-cli availability get-by-property`** - Retrieves availability information for all room types within a specific property for a given date range
- **`lodgify-pp-cli availability get-by-room-type`** - Retrieves availability information for a specific room type within a property for a given date range
- **`lodgify-pp-cli availability list`** - Retrieves availability information for all properties and room types associated with the authenticated user for a given date range
- **`lodgify-pp-cli availability set`** - Updates the number of available units for a specific room type

### calendar

Availability calendar (v2)

- **`lodgify-pp-cli calendar get-by-property`** - Retrieves availability calendar data for a specific property for a given date range
- **`lodgify-pp-cli calendar get-by-room-type`** - Retrieves availability calendar data for a specific room type within a property for a given date range
- **`lodgify-pp-cli calendar get-by-user`** - Retrieves availability calendar data for all properties associated with the authenticated user for a given date range

### channel

Channel inventory mapping for OTAs

- **`lodgify-pp-cli channel`** - Retrieve Channel Inventory Mapping. Returns the Inventory Synchronization Feed used by OTAs and Channel Managers

### countries

Country codes lookup

- **`lodgify-pp-cli countries get`** - Returns a country by given his code
- **`lodgify-pp-cli countries list`** - Returns a list of all the available countries

### currencies

Currency codes lookup

- **`lodgify-pp-cli currencies get`** - Returns the currency with the given code
- **`lodgify-pp-cli currencies list`** - Returns a list of available currencies in Lodgify

### messaging

Messaging threads

- **`lodgify-pp-cli messaging <threadGuid>`** - Retrieve a message thread with the specified Id

### properties

Properties and their rooms, payments, addons, and rates

- **`lodgify-pp-cli properties get`** - Get the basic info for a given property
- **`lodgify-pp-cli properties get-room`** - Returns details for a given room in a property
- **`lodgify-pp-cli properties get-v2`** - Get the basic info for a given property
- **`lodgify-pp-cli properties list`** - Returns the list of completed properties for a given user
- **`lodgify-pp-cli properties list-addons`** - Returns a list of available addons for the given property
- **`lodgify-pp-cli properties list-deleted`** - Returns a paged list of all deleted properties since some date
- **`lodgify-pp-cli properties list-payments`** - Returns a list of available payments for a given property
- **`lodgify-pp-cli properties list-rooms-v2`** - Returns all the roomtypes available for a given property
- **`lodgify-pp-cli properties list-v2`** - Returns a paged list of all properties

### quote

Booking quote calculation

- **`lodgify-pp-cli quote get`** - Calculates a quote for a specific property and stay period
- **`lodgify-pp-cli quote get-v2`** - Gets a quote for a property

### rates

Nightly rates and rate settings

- **`lodgify-pp-cli rates calendar`** - Returns simplified nightly rates calendar for rental, requested by houseId and roomTypeId
- **`lodgify-pp-cli rates calendar-v2`** - Returns nightly rates calendar for rental, requested by houseId and roomTypeId
- **`lodgify-pp-cli rates settings`** - Returns rate settings for the houseId
- **`lodgify-pp-cli rates update`** - Sets the rates for given property and room type

### reservation

Bookings and enquiries (v1 reservation endpoints)

- **`lodgify-pp-cli reservation add-booking-messages`** - Add one or more messages for a specific booking
- **`lodgify-pp-cli reservation add-enquiry-messages`** - Add one or more messages for a specific enquiry
- **`lodgify-pp-cli reservation batch-delete`** - Performs a batch deletion of bookings and enquiries
- **`lodgify-pp-cli reservation batch-not-replied`** - Performs a batch mark as not replied for a collection of bookings and enquiries
- **`lodgify-pp-cli reservation batch-replied`** - Performs a batch mark as replied for a collection of bookings and enquiries
- **`lodgify-pp-cli reservation book`** - Changes the status of a booking to Booked
- **`lodgify-pp-cli reservation checkin`** - Sets the check-in time for a booking
- **`lodgify-pp-cli reservation checkout`** - Sets the check-out time for a booking
- **`lodgify-pp-cli reservation create-booking`** - Creates a new booking in the system
- **`lodgify-pp-cli reservation create-callmeback`** - Creates a new CallMeBack Request
- **`lodgify-pp-cli reservation create-enquiry`** - Creates a new general enquiry in the system
- **`lodgify-pp-cli reservation create-payment-link`** - Generates a payment link for the booking
- **`lodgify-pp-cli reservation create-quote`** - Creates a new Quote for a specific booking
- **`lodgify-pp-cli reservation decline-booking`** - Declines a booking, changing its status to Declined
- **`lodgify-pp-cli reservation decline-enquiry`** - Declines an enquiry, changing its status to Declined
- **`lodgify-pp-cli reservation delete-booking`** - Moves a booking to the trash
- **`lodgify-pp-cli reservation delete-enquiry`** - Moves an enquiry to the trash
- **`lodgify-pp-cli reservation get-booking`** - Retrieves the full details of a specific booking
- **`lodgify-pp-cli reservation get-enquiry`** - Retrieves the full details of a specific enquiry
- **`lodgify-pp-cli reservation get-payment-link`** - Retrieves the payment link URL for a booking's quote
- **`lodgify-pp-cli reservation get-quote`** - Retrieves the quote details associated with a booking
- **`lodgify-pp-cli reservation list-inbox`** - Retrieves a paginated list of bookings and enquiries from the inbox, with optional filtering
- **`lodgify-pp-cli reservation mark-booking-not-replied`** - Marks a booking as not replied
- **`lodgify-pp-cli reservation mark-booking-replied`** - Marks a booking as replied
- **`lodgify-pp-cli reservation mark-enquiry-not-replied`** - Marks an enquiry as not replied
- **`lodgify-pp-cli reservation mark-enquiry-replied`** - Marks an enquiry as replied
- **`lodgify-pp-cli reservation not-read`** - Retrieves the total count of unread bookings and enquiries
- **`lodgify-pp-cli reservation recover-booking`** - Restores a booking that was previously moved to the trash
- **`lodgify-pp-cli reservation recover-enquiry`** - Restores an Enquiry that was previously moved to the trash
- **`lodgify-pp-cli reservation reopen-booking`** - Reopens a Booking, changing its status to Open
- **`lodgify-pp-cli reservation reopen-enquiry`** - Reopens an enquiry, changing its status to Open
- **`lodgify-pp-cli reservation request-payment`** - Requests a payment for the specified booking
- **`lodgify-pp-cli reservation tentative`** - Changes the status of a booking to Tentative
- **`lodgify-pp-cli reservation update-booking`** - Updates an existing Booking with the provided details

### reservations

Reservation operations (v2 endpoints)

- **`lodgify-pp-cli reservations checkin`** - Checkin a booking at the specified time
- **`lodgify-pp-cli reservations checkout`** - Checkout a booking at the specified time
- **`lodgify-pp-cli reservations create-payment-link`** - Create a payment link for a booking
- **`lodgify-pp-cli reservations get-booking`** - Get a booking by id
- **`lodgify-pp-cli reservations get-external-bookings`** - Get the list of external bookings belonging to the specified Id
- **`lodgify-pp-cli reservations get-payment-link`** - Retrieve the next payment link for a Booking
- **`lodgify-pp-cli reservations list-bookings`** - Retrieve a list of bookings matching the query parameters
- **`lodgify-pp-cli reservations update-key-codes`** - Updates the access key codes of rooms belonging to a given booking

### webhooks

Webhook subscriptions

- **`lodgify-pp-cli webhooks list`** - User's webhooks
- **`lodgify-pp-cli webhooks subscribe`** - Subscribes to a Lodgify webhook
- **`lodgify-pp-cli webhooks unsubscribe`** - Unsubscribes from a Lodgify webhook


## Output Formats

```bash
# Human-readable table (default in terminal, JSON when piped)
lodgify-pp-cli availability list

# JSON for scripting and agents
lodgify-pp-cli availability list --json

# Filter to specific fields
lodgify-pp-cli availability list --json --select id,name,status

# Dry run — show the request without sending
lodgify-pp-cli availability list --dry-run

# Agent mode — JSON + compact + no prompts in one flag
lodgify-pp-cli availability list --agent
```

## Agent Usage

This CLI is designed for AI agent consumption:

- **Non-interactive** - never prompts, every input is a flag
- **Pipeable** - `--json` output to stdout, errors to stderr
- **Filterable** - `--select id,name` returns only fields you need
- **Previewable** - `--dry-run` shows the request without sending
- **Explicit retries** - add `--idempotent` to create retries and `--ignore-missing` to delete retries when a no-op success is acceptable
- **Confirmable** - `--yes` for explicit confirmation of destructive actions
- **Piped input** - write commands can accept structured input when their help lists `--stdin`
- **Offline-friendly** - sync/search commands can use the local SQLite store when available
- **Agent-safe by default** - no colors or formatting unless `--human-friendly` is set

Exit codes: `0` success, `2` usage error, `3` not found, `4` auth error, `5` API error, `7` rate limited, `10` config error.

## Health Check

```bash
lodgify-pp-cli doctor
```

Verifies configuration, credentials, and connectivity to the API.

## Configuration

Config file: `~/.config/lodgify-pp-cli/config.toml`

Static request headers can be configured under `headers`; per-command header overrides take precedence.

Environment variables:

| Name | Kind | Required | Description |
| --- | --- | --- | --- |
| `LODGIFY_API_KEY` | per_call | Yes | Set to your API credential. |

### agentcookie (optional)

If you use agentcookie to sync secrets across machines, this CLI auto-adopts agentcookie-managed credentials with no extra setup. When the daemon writes to this CLI's config, `lodgify-pp-cli doctor` reports `agentcookie: detected` and `auth-status` labels the source as `agentcookie`. Skip this section if you don't use agentcookie - the CLI works the same as any other.

## Troubleshooting
**Authentication errors (exit code 4)**
- Run `lodgify-pp-cli doctor` to check credentials
- Verify the environment variable is set: `echo $LODGIFY_API_KEY`
**Not found errors (exit code 3)**
- Check the resource ID is correct
- Run the `list` command to see available items

---

Generated by [CLI Printing Press](https://github.com/mvanhorn/cli-printing-press)
