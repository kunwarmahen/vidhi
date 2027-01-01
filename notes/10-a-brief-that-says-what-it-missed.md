# A brief that says what it missed

The ready-made morning brief read the weather, the mail and the
headlines. It had no calendar, which is the first thing most people want
from a morning brief, and when the mail couldn't be read it said nothing
about it: a brief with no mail in it looked the same whether nobody had
written or the sign-in had ended.

The other way to have a brief is to ask an agent for one each morning.
On a model at home that took 2 to 34 minutes, mostly 6 to 16, because the
agent works out again every day what to read and how. It also read its
sources one after another, and its answer changed shape from day to day.

## What changed (version 2)

**THE CALENDAR IS READ AS A PAGE.** A step opens Google Calendar's day
view with the sign-in Setu already keeps for Google (`google_open`), and
the page lists each event with its time, its place and its calendar. No
new connector, no model, 10 to 17 seconds. It is today only, so there
are no dates for the model to work out.

**A PART THAT COULDN'T BE READ IS NAMED.** An optional step that fails
gives nothing, and the prompt says what nothing means: the part was not
read, so the brief ends *Couldn't read: mail.* A part that was read and
is empty is left out. A page that turns out to be a sign-in page counts
as not read. The model is told never to guess.

**A PART YOU DON'T USE IS A STEP YOU TAKE OUT.** Without Google or Gmail
in Setu, the brief would say so every morning. On the canvas, delete that
step, and its lines (`My unread mail …` and `{{mail}}`) in *Write the
brief*. Deleting only the step is refused, and the bar at the bottom says
which name is missing.

**OPENING A PAGE AS YOU IS SAID BEFORE YOU INSTALL.** `google_open` only
reads, but it reads with your sign-in. *Look inside* and a marketplace
review now say *OPENS A PAGE SIGNED IN AS YOU*, in place of the general
*not a plain read: check what it does*.

## Seen working

With `qwen3.8-64k:latest`, in a state folder of its own with no Dvara,
so nothing was sent:

| Run | What could be read | It ended | Took |
|---|---|---|---|
| alone | weather, calendar, headlines | *Couldn't read: mail.* | 59 s |
| beside the next one | the same | *Couldn't read: mail.* | under 1 min 50 s |
| beside the last one | the calendar's address broken on purpose | *Couldn't read: calendar, mail.* | under 1 min 50 s |

The first two gave the same five events in the same order with the same
times. None made up an event or a message.

## Not here

* **Money, to-dos, the phone.** The agent's brief can read them; this
  one doesn't. A step for a broker or a notes app is one box on the
  canvas, but it is different in every house.
* **An installed copy changed by itself.** A routine you installed is
  yours, and stays at the version you installed. To take the new one:
  `vidhi install morning-brief --replace`, with your `--input`s again.
