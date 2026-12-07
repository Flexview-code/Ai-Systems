# 05 Voice Receptionist

## Purpose
A caller phones a number, asks about availability (for example amenity room or
move-in elevator booking), and books a slot by speaking. The system checks a real
calendar through an API, confirms the booking out loud, and handles interruptions,
unclear speech, and errors gracefully.

## Inputs
- A phone number (Twilio)
- A speech provider (speech to text and text to speech, chosen in Plan phase)
- A test calendar (Google Calendar or a simple Supabase table to start)

## Process
1. Receive the call; stream audio to speech to text.
2. Claude decides what to say and which tool to call (check availability, book, cancel).
3. Tools call the calendar API; results go back to Claude.
4. Text to speech replies to the caller.
5. Handle interruptions (caller talks over the system), silence, and failed tool calls.
6. Log every call with transcript; score with the eval platform (02) using scripted test calls.

## Outputs
- `app/`, `output/PLAN.md`, `output/DECISIONS.md`, `output/DONE.md`
- `output/test-calls.md`: scripted call scenarios, including difficult ones

## Human check
Dimitrios makes at least 10 real test calls, including deliberately messy ones.
Tell callers they are speaking with an automated system.

## Key concepts to teach
Speech to text, text to speech, latency, turn-taking and barge-in, tool calling,
API integration, error recovery, call logging and privacy.

## Done when
A caller can book, change, and cancel by voice; errors end politely with a fallback
(take a message); eval scores recorded in 02.
