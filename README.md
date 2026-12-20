# 📝 MeetingScribe: who promised what, and by when?

[![CI](https://github.com/sharatchandrasai999-sketch/meetingscribe/actions/workflows/ci.yml/badge.svg)](https://github.com/sharatchandrasai999-sketch/meetingscribe/actions/workflows/ci.yml) ![Python](https://img.shields.io/badge/python-3.10%2B-blue) ![Dependencies](https://img.shields.io/badge/dependencies-none-brightgreen) ![License](https://img.shields.io/github/license/sharatchandrasai999-sketch/meetingscribe) [![Live demo](https://img.shields.io/badge/live%20demo-run%20in%20browser-brightgreen)](https://sharatchandrasai999-sketch.github.io/meetingscribe/)

**The meeting ended an hour ago. Who said they would send the budget, and was it Friday or Monday?**

MeetingScribe turns a plain-text meeting transcript into a **short summary** and a list of **action items with owners and due dates**. On the sample transcript it finds **5 action items across 3 owners**, with **4 due dates** in four different formats ("by Friday", "2026-11-12", "next Monday", "March 5").

| | |
|---|---|
| ▶️ **Live demo** | [sharatchandrasai999-sketch.github.io/meetingscribe](https://sharatchandrasai999-sketch.github.io/meetingscribe/) (runs this repo's real Python code in your browser) |
| 💻 **Code** | this repo, `src/meetingscribe/` |
| ✅ **Tests** | 11 passing in CI on every push |

![MeetingScribe live demo: summary plus 5 action items with owners and due dates](docs/screenshots/demo.png)

---

## The problem

Action items get lost in meeting notes. Somebody types "Mike needs to finish the test suite by the 12th" into a long transcript and nobody sees it again. MeetingScribe pulls those lines out into a checklist with a name and a date next to each one.

## What it does

| Output | How |
|---|---|
| **Action items** | lines with action words ("will", "needs to", "TODO", "action:", "follow up", "assign") or a "by &lt;date&gt;" deadline |
| **Owner** | a name at the start of the line, or the name after "assign to"; otherwise "Unassigned" |
| **Due date** | a small regex for `YYYY-MM-DD`, "March 5", "by Friday" and "next Monday", kept as written; `null` when none is stated |
| **Summary** | the first three sentences of the transcript, copied verbatim |

**No LLM involved.** This is plain string matching, not a model. Nothing is generated or paraphrased, and no API key is needed.

## How it works

```mermaid
flowchart LR
    A[meeting.txt] --> B[Split into lines<br/>and sentences]
    B --> C[First 3 sentences<br/>= summary]
    B --> D{Action words?}
    D -- yes --> E[Owner: name at line start]
    E --> F[Due: date regex]
    F --> G[Action item]
    D -- no --> X[skip]
    C & G --> H[Text or JSON output]
```

## Example output

```
$ meetingscribe examples/sample_meeting.txt
Summary
-------
We reviewed the pricing bug from last week and agreed the warning fix is the priority. ...

Action Items
------------
1. [Owner: Sarah] Sarah will send the updated budget spreadsheet by Friday. [Due: by Friday]
2. [Owner: Mike] Mike needs to finish the extracteval test suite by 2026-11-12. [Due: 2026-11-12]
3. [Owner: Priya] Priya will draft the release notes for v0.2.0 next Monday. [Due: next Monday]
4. [Owner: Sarah] Sarah to confirm the PyPI publisher setup with the team.
5. [Owner: Mike] Mike to review the pull request for the token counter by March 5. [Due: March 5]
```

JSON output (`--format json`) is `{"summary": ..., "action_items": [{"owner", "task", "due"}]}`, with `"due": null` when no date is stated.

## Project layout

```
meetingscribe/
├── src/meetingscribe/
│   ├── extract.py      # action words, owner, due-date regex, summary
│   ├── cli.py          # `meetingscribe` command, text and JSON output
│   └── __main__.py
├── examples/sample_meeting.txt
├── tests/test_meetingscribe.py
├── .github/workflows/ci.yml
└── pyproject.toml
```

## Run it yourself

```bash
git clone https://github.com/sharatchandrasai999-sketch/meetingscribe.git
cd meetingscribe
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -e .

meetingscribe examples/sample_meeting.txt
meetingscribe examples/sample_meeting.txt --format json
```

Input is a `.txt` transcript; there is no audio transcription step.

## Tests

```bash
pip install pytest
python -m pytest
```

11 tests cover owner, task and due extraction, ISO and month dates, "next Monday" and TODO lines, lines with no action, unassigned items, the summary, both output formats and a clean error for a missing file.

## Limitations and next steps

- Owners are found only when the name starts the line ("Sarah will ...") or follows "assign to", not in "Can you do this, Sarah?".
- Due dates are kept as text ("next Monday"), not turned into calendar dates.
- The summary is the opening of the transcript, not the key decisions.
- Next: add speech-to-text for audio input, and an optional LLM summary behind a flag.

## License

MIT, see [LICENSE](LICENSE).
