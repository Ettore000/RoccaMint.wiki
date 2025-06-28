# Sentinel

A simple Telegram bot written in Python.

## Requirements

* Python 3.8 or higher
* The `python-telegram-bot` library

## Configuration

Set the `TELEGRAM_TOKEN` environment variable using the token provided by BotFather:

```bash
export TELEGRAM_TOKEN=your_token_here
```

## Launch

Run the main script:

```bash
python3 sentinel.py
```

## Project Structure

* `sentinel.py` – main entry point of the application
* `util/` – utility functions
* `handlers/` – one file per Telegram command

## Main Commands

* `/start` – registers the user
* `/aggiungi <minutes>` – adds minutes to the counter
* `/status` – shows total accumulated time
* `/attuale` – displays the current activity
* `/ferma` – pauses reminders
* `/riprendi` – resumes reminders
* `/annulla` – cancels the last addition
* `/piano` – shows the active plan
* `/set_piano <name>` – switches the active plan
* `/test_giornaliero` and `/test_settimanale` – generate placeholder charts