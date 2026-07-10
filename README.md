# Basic Chatbot

A simple rule-based command-line chatbot built with Python. It matches user input against a small set of predefined phrases and responds accordingly.

## Features

- Rule-based responses using `if`/`elif` matching
- Case-insensitive and whitespace-tolerant input handling
- Runs in a continuous loop until the user says "bye"
- Handles empty input gracefully

## Requirements

- Python 3.6+
- No external dependencies (standard library only)

## Usage

Run the script from the command line:

```bash
python chatbot.py
```

Example session:

```
Chatbot: Hi! I'm a simple chatbot. Type 'bye' to end the chat.
You: hello
Chatbot: Hi!
You: how are you
Chatbot: I'm fine, thanks!
You: what's the weather like
Chatbot: Sorry, I don't understand that. Try saying 'hello', 'how are you', or 'bye'.
You: bye
Chatbot: Goodbye!
```

## Recognized Phrases

| Input            | Response                                  |
|-------------------|--------------------------------------------|
| `hello` / `hi`     | Hi!                                        |
| `how are you`      | I'm fine, thanks!                          |
| `bye`              | Goodbye! (also ends the chat)              |
| *(empty input)*    | Please type something.                     |
| anything else      | Sorry, I don't understand that. Try saying 'hello', 'how are you', or 'bye'. |

> Matching is exact after lowercasing and trimming whitespace — phrases must match one of the recognized inputs exactly (e.g. "hello there" will not match "hello").

## Project Structure

```
chatbot.py   # Response logic (get_response) and main chat loop (chatbot)
```

## Notes / Limitations

- Responses are based on exact phrase matching, not natural language understanding — the chatbot won't recognize synonyms, typos, or partial matches.
- All conversation logic is contained in a single file with no external state or memory between sessions.
- To add new responses, extend the `if`/`elif` chain in `get_response()`.
