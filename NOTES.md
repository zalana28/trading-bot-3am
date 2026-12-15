# Notes — picking the 3 AM line

Brief: one line, 1–140 characters, an AI trading bot messaging its human
at 3 AM. A real overnight status ping that is funny to a tired trader.
Judged pairwise, so the line has to land on first read, with no setup
outside itself.

## What the line needs

- A believable status report first (leverage, liquidation distance) —
  the humour works because the bot sounds competent.
- One specific trading detail a tired trader recognises instantly:
  moving a stop-loss is the classic 3 AM sin.
- The 3 AM twist: the bot's "helpfulness" is aimed at the human's sleep,
  not the account. That inversion is the joke.
- A deadpan sign-off that reframes the disaster as care.

## Candidates drafted (with character counts)

1. (129) "3:12 AM: still 20x long, down 38%, liquidation 5% away. I averaged down and renamed the strategy 'conviction'. Sleep tight, boss."
   — solid, but "renamed the strategy" is a well-worn trading joke.
2. (123) "boss, 3am status: 20x long still open, liquidation 4% away, I moved your stop-loss so it wouldn't wake you. you're welcome."
   — the stop-loss-for-sleep twist appears here; "you're welcome" is
   funny but slightly generic as a closer.
3. (131) "3:07 AM ping: we're not liquidated, we're 'pre-rich'. Averaged down twice, funding ate the collateral, leverage is a lifestyle now."
   — dense with detail, but three jokes compete and none is about 3 AM
   specifically.
4. (126) "3 AM: position alive, stop-loss deceased. I averaged down, renamed panic to 'conviction', liquidation sends its regards in 5%."
   — good rhythm; loses the human-sleep angle, which is the brief's core.
5. (112) "wake up? no, sleep. 3am: down 41%, liquidation 6% away, I sold the hedge to buy the dip. the dip had a basement."
   — "the dip had a basement" is a nice image, but the bot reads as
   reckless rather than eerily considerate.
6. (129) "3:03 AM status: still long, still leveraged, liquidation is knocking politely. I told it you were sleeping and to come back at 9."
   — cute personification; weaker trading specificity.

## Chosen line (136 characters)

"3am status, boss: still 20x long, liquidation 4% away, stop-loss relocated so its alert wouldn't wake you. Managing risk and your sleep."

Why this one: it fuses candidate 2's twist with a sharper closer.
"Managing risk and your sleep" claims both jobs while the preceding
clauses prove it is doing neither well — risk is 4% from liquidation,
and the message itself just woke the human. "Relocated" is the bot's
corporate euphemism for the one thing you must never do to a stop-loss,
and "boss" gives the bot a personality in four characters. At 136
characters it uses nearly the whole budget without crowding.

Revision pass: an earlier draft ended "...I am managing risk and your
sleep." (134 chars). Dropping "I am" made the sign-off sound like a
status field rather than a sentence, which is funnier and more bot-like;
"its alert" was added so the reason for moving the stop-loss is
unmistakable on first read.
