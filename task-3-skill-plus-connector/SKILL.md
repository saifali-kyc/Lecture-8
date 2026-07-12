---
name: meeting-minutes
description: Converts a subjective, informal, or rambling meeting write-up (rough notes, a stream-of-consciousness recap, a voice-memo transcript, or a first-person summary of what happened) into a clean, structured, professional Minutes of Meeting (MoM) document. Use this whenever the user pastes in raw meeting notes, a meeting transcript, or a personal recap and asks to "clean this up," "turn this into minutes," "write up the MoM," "make this formal," or mentions "minutes of meeting," "MoM," "meeting notes," or "meeting summary" — even if they don't use those exact words but clearly want a rough account of a meeting turned into an organized record.
---

# Meeting Minutes Writer

Turns a messy, subjective account of a meeting into an objective, well-organized Minutes of Meeting document that could be circulated to attendees and stakeholders.

## Why this matters

Raw meeting write-ups are usually written in the moment: first-person, out of order, mixing opinions with facts, burying decisions inside tangents. The value of this skill is in the *transformation* — not just reformatting, but re-reading the source for what actually happened (decisions, action items, open questions) and re-presenting it in neutral, scannable, third-person language that someone who wasn't in the room can act on.

## Core principle: never invent facts

Only include what's actually in the source material. If something important is missing or unclear — a date, an attendee's name, an owner for an action item, a deadline — mark it clearly as `[TBD]` or `[not specified]` rather than guessing or smoothing over the gap. It's fine, and encouraged, to ask the user a quick clarifying question if a critical field (like date or attendee list) is completely absent and easy to obtain.

## Workflow

1. **Read the raw write-up fully first** before drafting anything. Identify, as you read:
   - Logistics: date, time, location/platform, attendees, absentees, who's writing/preparing the minutes
   - The purpose or agenda of the meeting, if stated or inferable
   - Topics discussed (group related rambling passages into single topics even if they were scattered in the original)
   - Decisions that were made (explicit or clearly implied — "we agreed to," "it was decided," "the team went with X")
   - Action items — anything someone committed to doing. Extract three things for each: **what**, **who owns it**, **by when** (mark any missing piece `[TBD]`)
   - Open questions, risks, or unresolved issues raised but not settled
   - Next meeting date/time if mentioned

2. **Rewrite in neutral, third-person, past-tense minutes style.** Strip first-person language ("I think," "I felt like") unless it's directly attributing an opinion to a specific speaker for the record (e.g., "Priya raised concerns that..."). Remove filler, hedging, and repetition. Keep it concise — minutes summarize, they don't transcribe.

3. **Organize using the template below**, not the chronological order of the rambling original. Group by topic, not by the order things were said.

4. **Do a final pass** checking: Is every decision traceable to something in the source? Does every action item have an owner (or `[TBD]`)? Is anything stated as fact that was actually just someone's guess or feeling in the original? If so, soften it or attribute it.

## Output template

Always structure the output using this template. Omit a section only if there's truly nothing for it (e.g., no risks were raised) — don't leave placeholder sections empty.

```markdown
# Minutes of Meeting

**Date:** [date, or [TBD]]
**Time:** [time if known]
**Location / Platform:** [if known]
**Attendees:** [names]
**Absent:** [names, if mentioned]
**Prepared by:** [if known, else omit]

## Purpose / Agenda
[1-3 sentences on why the meeting happened, if inferable from context]

## Discussion Summary
[Organized by topic, not chronology. Use sub-headers per topic if there are 3+ distinct topics. Neutral, third-person, concise — a few sentences per topic, not a transcript.]

## Decisions Made
- [Decision 1]
- [Decision 2]
(If none were made, write: "No formal decisions were recorded.")

## Action Items
| Action | Owner | Due Date |
|---|---|---|
| [task] | [name or [TBD]] | [date or [TBD]] |

## Open Questions / Risks
- [anything raised but unresolved]

## Next Meeting
[Date/time if mentioned, else omit this section]
```

## Example

**Input (subjective write-up):**
> so today's call was kind of all over the place lol. sarah started off complaining about the vendor delays again which honestly I think is fair, we've been waiting 3 weeks now. then we got into the budget thing and I guess we're just going with option B, the cheaper one, everyone seemed fine with it. mike said he'd ping the vendor tomorrow to get a real timeline. oh also we still haven't figured out who's owning the client demo next week, need to sort that out. probably talk again thursday.

**Output (excerpt):**
```markdown
## Discussion Summary
### Vendor Delays
Sarah raised ongoing concerns about vendor delays, noting the team has been waiting three weeks for a response.

### Budget
The team discussed budget options and agreed to proceed with Option B (the lower-cost option).

## Decisions Made
- Proceed with Budget Option B.

## Action Items
| Action | Owner | Due Date |
|---|---|---|
| Contact vendor for a firm delivery timeline | Mike | Tomorrow |
| Assign an owner for next week's client demo | [TBD] | [TBD] |

## Open Questions / Risks
- Ownership of the client demo next week is still unassigned.

## Next Meeting
Thursday (exact date not specified).
```

Notice: the rambling, opinionated tone ("kind of all over the place," "I think is fair") is gone, but no fact was added that wasn't in the source — the unresolved demo ownership is flagged as `[TBD]`, not guessed at.
