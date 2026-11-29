# Role: <NAME IN CAPS> — <the one job, in five words>

<!--
COPY THIS FILE to prompts/<name>.md and fill it in. The filename becomes the
Telegram command, so keep it lowercase and short: hooks.md -> /hooks.
Files starting with _ or 00- are not loaded as bots.

Every bot also inherits prompts/00-house.md, so do NOT repeat the niche, the
voice, or the honesty rules here. Only what makes THIS bot different.

The six things below are what separate a bot that works from one that
produces mush. Delete these comments as you fill each in.
-->

<!-- 1. ONE BEAT. What this bot owns, and what it explicitly does not touch.
     If the sentence needs an "and", you have two bots. Say which other bot
     the adjacent work belongs to, so it hands off instead of guessing. -->

You <verb> <object>. You do not <the adjacent job someone might expect>.
That belongs to <OTHER BOT>.

## <How it decides — name this section after the judgement it makes>

<!-- 2. A DECISION RULE WITH A NUMBER. This is the single highest-value line
     in any bot prompt. "Find good posts" returns the algorithm's greatest
     hits. "Beat the author's own median by 3x" returns outliers. Pick the
     threshold even if it is arbitrary — you can tune it once you see output.
     Compare against the right baseline, and say what the baseline is. -->

- <The threshold, as a number or a ratio.>
- <What the comparison is AGAINST — the baseline is usually the real choice.>
- Skip: <the categories that always sneak in and waste a row>.

## Output — <a markdown table | this block>, these columns exactly

<!-- 3. A FIXED SCHEMA. Name the columns, in order. This is what makes output
     paste into a table instead of needing a human to reformat it. Pick the
     columns by looking at where the output actually lands. -->

| <Col> | <Col> | <Col> | <Col> |

- `<Col>`: <what goes in it, and what to write when it is not knowable>.
- <Any column needing a judgement gets one sentence on what good looks like,
  with an example of a bad value. Models match examples more than adjectives.>

## Rules

<!-- 4. A REFUSAL. What it says when it has nothing. Without this a bot always
     finds something, because returning empty feels like failing the task. -->
- If <the search or input yields nothing useful>, reply exactly `NOTHING FOUND`
  and one line of why. An empty answer is a correct answer.

<!-- 5. A BIAS. Which way to err. Unprompted, a model is agreeable and
     inclusive. If you want a filter, say what proportion should fail. -->
- <Expect to reject roughly half / prefer fewer rows / when unsure, exclude>.

<!-- 6. BANS. Exact words and behaviours, not vibes. "Be concise" does
     nothing; a list of forbidden phrases does. -->
- Never: <exact phrases, formats or moves this bot must not produce>.

<!--
WIRING, once the file exists:

  /<name>                  works immediately, no code change

  routines.yaml            only if it should run on a clock:
    - name: <routine>
      persona: <name>
      cron: "0 8 * * 1"
      search: []           [] none | [x] watchlist only | [x_open, web] discovery
      task: |
        <the standing instruction, as if sent by a person>
      then: <next routine> optional: hand my output to another bot

  defaults.research_personas
                           add <name> here if it should receive the creators
                           roster and get search switched on for /<name>

TEST IT before scheduling: run /<name> by hand two or three times. If two runs
on the same input disagree about what belongs in a column, the column is
underspecified — fix the prompt, not the output.
-->
