# Amphetamine Dose | Alfred Workflow

A simple Alfred workflow that integrates with the [Amphetamine app](https://apps.apple.com/us/app/amphetamine/id937984704?mt=12) to keep your Mac awake. This workflow allows you to activate or deactivate Amphetamine and set it to stay awake for a specified duration or until a specific time, all from within Alfred.

## Prerequisites

- macOS
- [Alfred](https://www.alfredapp.com/) with Powerpack
- [Amphetamine](https://apps.apple.com/us/app/amphetamine/id937984704?mt=12) app (free from Mac App Store)

## Installation

1. Download the latest `.alfredworkflow` file from the releases
2. Double-click to install in Alfred
3. Make sure Amphetamine is installed and running

## Usage

### Basic Control

The `dose` command provides complete control over Amphetamine:

- **`dose`** - Shows current Amphetamine status, press Enter to toggle on/off
- **`dose [duration or time]`** - Set a specific wake duration or target time

### Examples

**Duration-based commands:**
- `dose 15` - Keep awake for 15 minutes
- `dose 1 30` - Keep awake for 1 hour and 30 minutes  
- `dose 2h` - Keep awake for 2 hours
- `dose i` - Keep awake indefinitely

**Time-based commands:**
- `dose 9:30` - Keep awake until the next 9:30 (AM/PM determined automatically)
- `dose 8am` - Keep awake until 8:00 AM
- `dose 11:40pm` - Keep awake until 11:40 PM
- `dose 14:30` - Keep awake until 2:30 PM (24-hour format)

**Status and control:**
- `dose status` or `dose s` - Show current status only
- `dose on` - Turn on indefinitely
- `dose off` - Turn off
- `dose toggle` or `dose t` - Toggle current state

### Advanced Features

**Display Sleep Control:**
Hold the Command key (⌘) while selecting any option to allow the display to sleep while keeping the system awake.

**Flexible Time Input:**
The workflow supports both 12-hour (AM/PM) and 24-hour time formats. When no AM/PM is specified, it automatically selects the next occurrence of that time.

**Smart Status Display:**
When you type just `dose`, the workflow shows:
- Current Amphetamine status (active/inactive)
- Remaining time if running with a timer
- Press Enter to toggle the current state

## Time Format Examples

| Input | Meaning |
|-------|---------|
| `dose 30` | 30 minutes from now |
| `dose 2h` | 2 hours from now |
| `dose 1 45` | 1 hour 45 minutes from now |
| `dose 9` | Until next 9:00 (AM or PM) |
| `dose 9:30` | Until next 9:30 (AM or PM) |
| `dose 9am` | Until 9:00 AM |
| `dose 9:30pm` | Until 9:30 PM |
| `dose 14:30` | Until 2:30 PM (24-hour) |

## Configuration

The workflow includes a user configuration option to set your preferred time display format:
- **12-hour format** (default): Shows times as "3:30 PM"
- **24-hour format**: Shows times as "15:30"

Access this setting through Alfred Preferences → Workflows → Amphetamine Dose → Configure Workflow.

## Troubleshooting

**Workflow not responding:**
1. Ensure Amphetamine is installed and running
2. Try typing `dose status` to test the connection
3. Restart Alfred if needed

**Times not working as expected:**
- The workflow uses your system's current time
- For ambiguous times (like "9:30"), it picks the next occurrence
- Use explicit AM/PM or 24-hour format for precision

## Credits

Created by **David Wong** ([@argsno](https://github.com/argsno))

## License

This project is open source. Feel free to modify and distribute.

## Support

If you encounter any issues or have suggestions, please open an issue on the [GitHub repository](https://github.com/vanstrouble/dose-alfred-workflow).
