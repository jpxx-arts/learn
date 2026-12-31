# Anki cards from personal errors

Use this protocol when the student wants to turn their own mistakes into spaced review.

## Goal

The log measures which patterns really recur. The deck trains small, reusable decisions without flooding the student with every isolated slip.

## Files

Keep these in `learn/anki/`:

- `error-log.tsv`: one line per confirmed occurrence;
- `cards.tsv`: unique cards, ready to import into Anki.

The log must contain these tab-separated columns:

```text
date	error_key	source	learner_form	target_form	category	notes
```

Use the same `error_key` for manifestations of the same mechanism. Preserve the student's actual wording in `learner_form`; don't invent quotes when the transcription is uncertain.

The deck must be a tab-separated UTF-8 text file:

```text
#separator:Tab
#html:true
#tags column:3
#columns:Front	Back	Tags
```

Each following line contains `Front`, `Back` and `Tags`. Keep one card per linguistic decision, not necessarily one card per sentence or occurrence.

## When to record

Record an occurrence only when:

1. the form the student produced is known with confidence;
2. it is unsuitable for the meaning they intended;
3. the correction was verified during the review.

Don't record as a personal error a hypothesis based only on uncertain speech recognition. An isolated typo, recognised as a lapse of attention, may go into the log, but must not generate a card automatically.

## When to create a card

Before the card, ask the student to try to repair the sentence. Create or update the card after they understand and accept the distinction. A card is justified when at least one of these criteria applies:

- the same mechanism has appeared twice;
- the error harms clarity, meaning or professional image;
- the student explicitly wants to memorise the distinction.

Later occurrences add to the log; they don't duplicate the card. Update the example only if the new context makes the decision clearer or more transferable.

## Building the card

- Front: a short personal context and one objective decision.
- Back: the answer, a minimal contrast and a brief explanation.
- Use grammatical terminology only at the level the student has already learned.
- Include correct alternatives when the choice depends on the meaning.
- Add stable tags, such as `personal-error`, the category and the date of origin.
- Avoid asking for a full translation, memorising paragraphs or correcting several mechanisms on the same card.

See the Anki manual on importing text files for headers, separators, HTML and the tags column: <https://docs.ankiweb.net/importing/text-files.html>.
