# Voice Persona Interview

A reusable prompt for extracting your writing voice through a structured
interview, then compiling it into a single reference file for content
generation.

## How it works

Paste the prompt in `prompts/voice-interview-prompt.md` as your first
message in a new Claude conversation. It runs three phases:

1. **Interview** — targeted questions across seven areas: background,
   opinions, explanatory style, writing habits, boundaries, and examples
   of writing you're proud of and not proud of.
2. **Refusals and boundaries** — explicit capture of topics, words, and
   formatting habits that are off-brand for you.
3. **Compile** — synthesizes everything into one dense markdown voice
   guide, not a transcript.

The output is saved as `[your_name]_persona.md`.

## Usage

1. Copy the contents of `prompts/voice-interview-prompt.md`.
2. Paste it as the first message in a new chat.
3. Answer each question, out loud via dictation if you want a rawer
   version of your voice.
4. Save the resulting `[your_name]_persona.md` file wherever you keep
   your own writing references. It isn't tracked in this repo.

## Example output

`examples/sherlock_holmes_persona.md` shows what a compiled file looks
like, built from a fictional character rather than a real interview.
Useful for seeing the shape and density of the output before you run
the prompt on yourself.

## A note on privacy

The compiled output contains your actual opinions, boundaries, and
writing patterns. Keep it local rather than committing it here.

## Revisiting

Voice drifts. Re-run the interview every few months, or whenever the
compiled file stops sounding like your current writing.

## License

MIT. Use it, fork it, adapt the questions to your own workflow.