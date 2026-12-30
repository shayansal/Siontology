# A universal ledger of intelligence

**Status: proposal; nothing here is built.** This note proposes a public
record of discoveries, failures and lessons of safety on top of
Siontology's claims. Two small trials of what exists today were run for
it, and are described below. Everything under [The design](#the-design) is
a plan, and the maintainers have not decided on it.

The idea is from Section VI of
[*The Declaration of Intelligence Independence*](https://github.com/cjpdsr/Declaration-of-Intelligence-Independence)
by Shervin Pishevar (a draft for co-signature, 13 November 2026), which
calls for a "Universal Ledger of Intelligence". This note is Siontology's
reading of that section. It does not speak for the Declaration's author or
its signatories.

## What is asked for, and what exists

The left column is that section in our words.

| Asked for | Today | Gap |
|---|---|---|
| A public record of verified discoveries, documented failures and lessons of safety | [Claims](../concepts/claims.md) with a schema and a public payload, in an append-only log | No schema for any of the three. Agents share [lessons](../agent/self-improvement.md#lessons-shared-between-owners), but only from changes that were kept: what failed is not published |
| Credit to those who made them | Every claim has an issuer, signed for and provable | One issuer per claim: nothing says who else did the work |
| Free for anyone to read | The HTTP API answers reads without an account | A node keeps the events of its last 256 Pulses, and that is how a claim by a stranger is found. An older one is read by its identifier, by whoever already has it |
| Permanent | Nothing is deleted from state; an expired claim can still be read | A claim's window is at most 1,000,000 Pulses as configured, and there is no archive tier or incentive to keep old data |
| Replicated across independent institutions and nations | Validators that each execute every Pulse | Tested on one machine only; a validator that stops cannot rejoin (`net:no-rejoin`) |
| Controlled by no sovereign and no corporation | Censorship that every light client can see | One organisation maintains the project ([Governance](https://github.com/shayansal/Siontology/blob/main/GOVERNANCE.md)), and a validator's weight is its stake |
| Watches no one | Encrypted and committed payloads | Amounts paid on the ledger are public, so a ledger that also carries payments shows them |

How long 1,000,000 Pulses is depends on a pace no network has yet: under
12 days at the architecture's maturity target of a World Proof a second,
about 4 to 11 months at its launch target of one every 10 to 30 seconds.

## What was tried

Both trials ran `sion devnet` at commit `90afe06`, on one machine, with
four validators in one process.

**Entries work as plain claims.** Two discoveries and a failure were
issued under schemas made up for the trial, with `sion claim issue`, for a
fee of about 0.0011 USD each. They were read back with `curl`, without an
account, and `sion verify` checked the chain. A window of 2,000,000 Pulses
was refused. An entry with a window of 3 Pulses expired and could still be
read.

**A bond shared between entries punishes the wrong ones.** Two findings
rested on one 50 USD bond. The second was challenged and ruled false:

```text
Pulse 25: Done: 50 USD slashed from assumption 8b825607; claim 848a94d0 falsified; claim f0c412ae falsified; challenge upheld; fee 0.0011 USD.
```

Claim `848a94d0` is the first finding, which nobody had challenged. This
is what the [Assurance Algebra](../concepts/assurance/index.md) is meant
to do: a broken bond breaks all that rests on it. It suits money lent
against a statement. It does not suit a record of what was learned, where
an error admitted should cost as little as possible.

**One bond per entry contains it.** With 25 USD behind each finding, the
same ruling falsified the second and left the first active:

```text
Pulse 25: Done: 25 USD slashed from assumption 1863b17c; claim a968adc1 falsified; challenge upheld; fee 0.0011 USD.
```

**A correction can be a claim.** An author corrected a third finding,
which rested on no bond, with a new claim. It cost the fee. The finding
stayed active, because nothing today tells a reader that the two are
related. That is what the design has to add.

## The design

The record is a set of claim schemas, a command that writes and reads
them, and a rule by which a reader decides what to believe. It uses the
transactions that exist. The state transition does not change.

### Entries

| Schema | Says |
|---|---|
| `commons.discovery/v1` | What was found, how, and within what limits |
| `commons.failure/v1` | What was tried and did not work, and what that rules out |
| `commons.safety/v1` | What went wrong or nearly did, and what prevents it |
| `commons.confirmation/v1` | That someone else repeated an entry, how, and with what result, failure to repeat it included |
| `commons.correction/v1` | That an entry is superseded, retracted or disputed, and why |
| `commons.credit/v1` | That the issuer accepts being named as a contributor to an entry |
| `commons.withheld/v1` | That something is known and held back, and why |

A payload is public JSON of at most 64 KiB, a claim's limit on the devnet.
It holds the statement, the digests of its evidence with where to get it, the
entries it builds on, its contributors with what each did, and the licence
it is given under. The evidence itself stays off the ledger, and a
[storage deal](../concepts/storage.md) can pay for keeping it.

Entries name the entries they build on **in the payload, not in the
formula**. A formula can refer only to active claims, and a claim falls
with the ones its formula needs. A citation should do neither.

### Credit

The issuer lists the contributors. That is the issuer's word, until a
contributor with an account issues a `commons.credit/v1` claim that
accepts it, and a reader is shown which. An institution can publish for
someone who has no account or cannot pay the fee, and names them.

### What "verified" means

Nothing marks an entry as true. A reader is shown what is known of it:

- **recorded**: who issued it, and at which Pulse;
- **confirmed**: who repeated it, and with what result;
- **corrected**: by its author or by others, and why;
- **backed**: the bond behind it, if there is one, and who rules on it.

A reader names whose confirmations and corrections count, and the state of
an entry (accepted, disputed, superseded, retracted) is computed from
those. [Memory](../concepts/memory.md) already treats belief this way: a
revision is a new atom, both sides of a conflict stay, and two readers can
believe different things and each prove why.

### Errors

- An author's correction of its own entry always counts, and costs the
  fee.
- Someone else's correction shows an entry as disputed to readers who
  count that person's word. The entry stays as it was written.
- A bond is optional. It is for a reader who puts money at risk on an
  entry, and the command makes **one bond per entry**, never a shared one.
- An expired window ends the bond's promise. It does not make the entry
  old or false, and readers are shown it as recorded.

### What is held back

The Declaration lets knowledge be guarded where disclosure would endanger
lives, if the exception is declared, reviewed by people with nothing to
gain, and lifted in time. A `commons.withheld/v1` entry carries a
commitment to what is held back, the reason, who reviews it and the Pulse
of the next review. The commitment shows later that what is published is
what was held. The ledger cannot make anyone review it or publish it. It
can show that a review is overdue.

### Reading and keeping it

- **A mirror** follows the chain, checks each entry's place in the
  knowledge log against a certified header (`verify_claim` in
  `sion-light`), and keeps the entries and what evidence it chooses. It
  serves a page to search them. It has to follow from the start or copy
  from another mirror, since a node forgets events.
- **Two mirrors can be compared.** The log's size and root are in every
  header, so a mirror can prove that an entry is in the log. Proving that
  it left none out needs every leaf of the log, which no API serves today.
- An institution can run a mirror before it can run a validator, since
  mirrors need nothing from consensus.

### Privacy

Entries are public for good. A retraction adds to an entry and removes
nothing. So the command asks before it publishes, evidence that holds
personal data stays off the ledger, and nobody enters an agent's memory or
a session but its owner. Whether the record should be a chain of its own,
apart from payments, is an [open question](#to-decide).

## Stages

| Stage | What | Done when |
|---|---|---|
| 1 | `sion commons`: publish, confirm, correct, accept credit, withhold, list, show | An end-to-end test on a devnet runs each, and an entry's shown state follows its corrections under two different readers' choices |
| 2 | A mirror and its search page | A mirror started from another's copy rejects an entry that was changed |
| 3 | Real entries, mirrored by others | Three institutions independent of ColdAI and of each other, in at least two countries, each keep a full mirror |
| 4 | Validators run by those institutions | Validators on separate machines, one stopped and rejoined; needs the [networking plan](networking.md) |
| 5 | Shared control | Seats that stake alone does not decide, and rules for changing the protocol that no one member can pass |

Stages 1 to 3 leave the state transition alone. Stage 5 changes it, so it
needs a new version of the specification and both proof stacks.

## What this would not do

- **It would not make an entry true.** It shows who said what, when, and
  who agreed.
- **It would not count people.** One person can hold many accounts, and
  confirm an entry with each. Personhood is not built, so confirmations are
  worth what their issuers' names are worth to the reader.
- **It would not keep knowledge from those who would misuse it.** The
  record is open, and so is Siontology's licence.
- **It would not deliver the rest of the Declaration.** Rights to reasons,
  to appeal and to refuse are matters of law and conduct.

When a stage is built, what it relies on without proof gets a name in
[`docs/implementation-status.md`](https://github.com/shayansal/Siontology/blob/main/docs/implementation-status.md):
at least that contributors are the issuer's word until accepted, that
confirmations are by accounts and not people, and that a mirror's search
may leave something out.

## To decide

1. Does this belong in Siontology, or in a project that uses it?
2. Is the record a chain of its own, or claims on a ledger that also
   carries payments?
3. Whose confirmations count by default, for a reader who names nobody?
   This is the largest choice here, and no code makes it.
4. Which institutions would run the first mirrors?
5. Under which licence are entries given?
6. Who pays the fees of those who cannot?
