# GTM Launch Plan, StreamLine (B2C)

| Field | Value |
|---|---|
| Feature | Spotlight curated rail |
| Goal | Engagement |
| Launch tier | M, Targeted |

## Goal & Audience
- **Goal:** Engagement, The rail acts on the exact step where engagement is being lost: the moment between opening the app and pressing play. Engagement has been plateauing because sessions end without a play, and the rail turns those sessions into plays. This is a hypothesis grounded in the research, not a proven result.
- **Target audience:** The rail's audience is subscribers who still open the app but can't pick something worth watching, represented by Priya. Tom, your anchor persona, is the win-back target.

## Launch Tier
- **M, Targeted**, Reach

Retained viewers like Priya see the rail without any announcement, since it sits at the top of the home screen. Reach is every active subscriber on a supported device, minus Samsung Tizen 2021+.
Lapsed viewers like Tom only see it if something tells them it exists. The digest email is the sole route, so reach here equals the consented, emailable lapsed segment. That segment is unsized, and sizing it is the first thing to do.

Revenue impact

The research contains no revenue or churn data, so I can't give a figure. The mechanism is: more qualified plays lead to fewer quiet disengagements, which leads to retention, and win-back adds reactivated subscriptions.
A simple sizing frame for the PRD is: reactivations (consented lapsed users × email click-through × reactivation rate) × monthly price, plus retained revenue (at-risk heavy viewers × churn reduction × monthly price).
It also lowers the cost of carrying 15,000 titles, since more of the catalog earns attention.
It's a hypothesis until a holdout test shows the lift.

What silence would risk

Tom never finds out. The rail is invisible to people who aren't opening the app, so the win-back half of the feature set does nothing.
The rail reads as one more row. Without a line saying a person picked these, it blends into the algorithmic rows, and the human-curation signal is lost.
The "warehouse" perception stays. The reputation compounds with every month of no visible change.
A competitor keeps owning "hand-picked." Tom's evidence is a rival doing this by email each week.
Measurement gets muddy. Without a defined audience, you can't separate the rail's effect from background engagement trends.
Why M, not the other sizes
S (no outreach): fails the Tom test. The email is the feature's only path to lapsed users, so some outreach is required.
M (targeted): matches the scope. The audience is specific (consented lapsed users and at-risk heavy viewers), and the build is a thin layer.
L (multi-channel): premature. The promise is "someone with taste picked this," and it depends on a curator showing up every week. It also isn't live on Samsung Tizen yet, so broad channels would send viewers to a feature some of them can't use.
XL (press, events): the riskiest, because a public "hand-picked" claim that breaks (a missed week, a pick that won't play) damages the trust the feature is built on. The press release I drafted is better held back until you have results.

## Channels
1. **Owned: Channel 1: Digest email to consented lapsed subscribers (Owned) Audience: Tom and others who left for a competitor's hand-picked list. Why here: The email is the only route to people who aren't opening the app. Tom already reads a competitor's two-films-a-week email, so he's used to this format. Role: Weekly digest with two picks and a "Play now" link, plus a one-time announcement to at-risk heavy viewers. Depends on: Marketing consent, and the reactivation path (M9).**
2. **Owned: Channel 2: The rail itself, with a first-time note (Owned) Audience: Active, overwhelmed viewers like Priya, and anyone who returns through the email. Why here: Priya is already in the app, in the exact moment of misery, so the best message is the rail at the top of the home screen. A short first-time line ("Picked by a person, refreshed weekly") makes sure it isn't read as one more algorithmic row. Role: Reach and explanation, with no campaign cost. Depends on: The device flag, since it won't appear on Samsung Tizen 2021+ in the first release.**
3. **Paid: Channel 3: Curator picks shared where recommendations are sought (Earned) Audience: Quality-seekers like Marcus and Sam, who trust people over the algorithm. Why here: The research suggests viewers look outside the app for what's worth watching, through review sites, Reddit, and friends. Shareable pick links and a named curator give people something to pass along on their own. Role: Awareness that grows from the content, with no outreach spend, as a lower-effort add-on to the two owned channels. Depends on: A shareable link per pick that lands on a Play or reactivation page, and a curator willing to be visible.**

## Enablement & Assets
At M size, Support needs the most, Sales needs a "why not" note more than a pitch, and CS needs a win-back script. Everything below is built from material that already exists in this plan. Team names are assumptions, since the research doesn't say how StreamLine's Sales, CS, and Support are organized.

What each team needs

Support (highest load)

Know what Spotlight is and isn't. It's a hand-picked rail and a weekly email, not personalized and not a replacement for My List.
Answers to the questions that will come in:
"Why don't I see the rail on my Samsung TV?" It's switched off on Tizen 2021+ until BUG-1042 is fixed.
"Why can't I add a pick to My List from the email?" The email uses "Play now" because watchlist sync (BUG-1058) is a known issue.
"How do I stop the emails?" One-click unsubscribe.
"I clicked Play now and was asked to pay." That's the reactivation path.
An escalation path for a pick that won't play, since that is the failure that breaks trust.

CS / retention (win-back)

The win-back story: Tom left because volume grew and the quality of his evenings fell, and the digest is the answer to that.
A short script for outreach to lapsed or at-risk heavy viewers, based on the two-picks-a-week idea.
Who gets the email: only consented lapsed users, and at-risk heavy viewers for the one-time announcement.

Sales / partnerships

The reason for the scope: your Sales owners asked for Watch Party and Offline Download, and both are out. They need to hear why, in terms of Tom's friction and the playback guardrail, plus what would bring each back.
What they can say externally: nothing about results yet. Until the holdout test reports, there are no numbers to quote.

Curators and the on-call engineer

Curators: a weekly workflow, the quality bar for a pick, and what to do if a pick fails.
Engineering: a runbook for the per-device switch and the pause rule.
Assets to build
Asset	For	Why it's needed
One-page feature brief	All teams	A shared definition of what's in and out
Support FAQ and reply macros	Support	Covers the four predictable questions above
Known-issues note (Tizen, My List)	Support	Prevents agents from promising what isn't live
Win-back outreach script	CS	Matches the email's two-picks promise
"Why we said no" note on Watch Party, Offline Download, Filters	Sales, Engineering	Heads off pushback on the Cut List
Curator playbook	Curators	Weekly steps, quality bar, replacement rule
Digest email template + announcement email	Marketing	The M-size launch channels
First-time in-app note	Design	Makes the rail read as human-picked
Metrics dashboard (qualified-play rate, playback success by device)	PM, leadership	Needed to judge the rollout and the pause rule
Rollout and pause runbook	Engineering	Operates the device flag and kill switch

Build first: the Support FAQ and known-issues note, the curator playbook, and the "why we said no" note. Those three prevent the earliest failures and cost the least. Design and marketing assets follow the screens already defined.

## Ownership, Budget & Timeline
- **Ownership & budget:** Owner per activity
Activity	Owner (role)	Name
PRD, scope, and the go/no-go on rollout	Product manager (you)  -	Keyur
Weekly picks, quality bar, replacing a failing pick	Curator (gap, see below) - Mark
Rail build, per-device flag and kill switch, tagged events	Engineer 1	- Jake
Digest email build, deep links, hand-off to reactivation	Engineer 2	- Mark
Rail, email, and error-state design, first-time note	Designer - Sejal
Email send, announcement, consent segment	Lifecycle or CRM marketer - Sejal
Consent and unsubscribe sign-off	Legal or privacy - Mark
Qualified-play and playback success dashboards, holdout test	Analyst or data lead - Janie
Support FAQ, macros, known-issues note	Support lead - Janie
Win-back outreach script	CS or retention lead - Janie
"Why we said no" note and Sales alignment	PM, with the Sales owners - Janie
Rollout and pause runbook	Engineering lead - Latham
Samsung Tizen BUG-1042 fix (dependency, not in this build)	Platform or TV engineering - Tom
- **Timeline:** About 14 weeks from kickoff to the first scale-up decision, with a hard gate at the end of each phase. Dates are relative (week 1 = first day of the build sprint) because the research has no calendar constraints. The timeline starts after four prerequisites that can't wait for the sprint.

Before Phase 1 (weeks -2 to 0)
Curator named and the quality bar written.
Baselines captured for playback success rate by device and for the current qualified-play rate, since every later gate compares against them.
Legal sign-off started on marketing consent for lapsed users.
Reactivation flow confirmed to return the user to the clicked title (M9).
Phase 1: Beta (weeks 1-5)

Weeks 1-3: build sprint (the 3-week NOW lane)

The rail, the digest email template, the editor workflow, source and device tags on play events, the per-device flag and kill switch, and the playback error screen.
Samsung Tizen 2021+ stays switched off.

Weeks 4-5: beta

The rail goes to internal users, then a small share of active viewers on supported devices, with a holdout group kept back.
The digest goes to a small consented lapsed sample.
The curator runs two real weekly cycles, so you learn whether the cadence is sustainable.

Gate to Phase 2:

Playback success rate is at or above baseline in every launched device segment.
The curator published both weeks on time.
Email "Play now" clicks reach playback, and lapsed users reactivate into the right title.
Tagged events show up correctly on the dashboard.
Legal has signed off.
Phase 2: Launch moment (weeks 6-7)
Before launch day: the Support FAQ, known-issues note, and macros go live, and the curator playbook and pause runbook are in place.
Launch day: the rail ramps to all supported devices, keeping a small holdout. The first full weekly digest goes to the consented lapsed segment, with the one-time announcement to at-risk heavy viewers. The in-app first-time note appears.
Week 7: the second digest goes out, and the team watches the dashboard daily for the first two weeks.
Not in this phase: paid media, press, and events, per the M size.

Gate to Phase 3: no pause trigger fired, no unresolved failing pick, and support volume is manageable.

Phase 3: Post-launch (weeks 8-14)
Weeks 8-11: weekly review of qualified-play rate, time-to-first-play, and playback success by device, plus support tickets and email unsubscribes. The curator replaces any pick that fails.
Around week 11-12: read the holdout test comparing viewers with and without the rail, on qualified-play rate and time-to-first-play.
Week 12-14 decision:
Move up to L if the lift is real, playback held, and the curator is reliable.
Add Samsung Tizen only after BUG-1042 is fixed and tested.
Consider the Could items, such as Add to My List on tiles (C1) once BUG-1058 is fixed.
Release the press release only after results exist.
Risks that move the dates
The curator slips. Every week of the beta and launch depends on picks being ready.
Legal consent takes longer than the sprint. The email then launches later than the rail.
Per-title or per-device logging doesn't exist. That adds engineering time before the beta gate can be judged.
The build is tight. Ten Must items for 2 engineers and 1 designer in 3 weeks leaves little slack, so if the sprint overruns, weeks 4-14 shift with it.

## Success Metrics
- **Metrics:** 1. Primary: qualified-play rate
Definition: the share of sessions where a viewer starts a title and watches at least 10 minutes within 10 minutes of arriving. Sessions that begin at an email link count.
Why it matches the goal: it measures the engagement problem directly, since Priya's session ends with a scroll and no play, and a qualified play is the opposite.
How to read it: compare viewers who see the rail against a holdout who don't, cut by source (rail or email) and device.
Target: [set after 2-4 weeks of pre-launch baseline].
2. Supporting: email-to-reactivation rate
Definition: of consented lapsed subscribers who receive the digest, the share who click "Play now," reactivate, and reach playback of that title.
Why it matches the goal: the rail can't reach Tom by itself. This shows whether the win-back half works, and it's the only metric that tests the email and reactivation path.
Watch for: drop-off between click and payment, which would point at the reactivation flow, not the picks.
Target: [set from past win-back campaign data].
3. Guardrail: playback success rate
Definition: play attempts that reach steady playback, divided by all attempts, with a buffering timeout or exit to the home screen counted as a failure.
Why it's here: if the rail works, more people press play, and a failed pick costs more than a bad one. It must not fall below the pre-launch baseline in any device segment, and a significant drop pauses the rollout on that device.
Segment: Samsung Tizen 2021+ and older TVs get their own lines.
- **Bad signal to watch for:** The signal that matters most is plays from the rail that don't reach 10 minutes. If rail clicks are healthy but qualified plays aren't, viewers are trying the picks and abandoning them, which means the curation isn't earning trust. That is the failure the whole feature is built to prevent.  The signals, ranked by how bad they are High rail clicks, low qualified plays. Viewers press play and leave within minutes. This means the picks aren't worth watching, or the pick fails to play. Check playback success on those titles first to tell the two apart. If playback is fine, the quality bar needs tightening. Playback success rate falling in any device segment. This is the guardrail breaking. It trips the existing pause rule, so the response is to pause the rollout on that device and not wait for the weekly review. Email clicks without reactivations. "Play now" gets clicked but people don't complete payment or reach playback. The picks are working, so the problem sits in the reactivation flow, and the win-back half of the feature isn't converting. Rising unsubscribes or spam complaints on the digest. Lapsed users are rejecting the email. Either the picks aren't landing or the cadence is wrong. Qualified plays concentrating on one or two picks. If everyone watches the same lead pick, the rail may be rebuilding Aisha's comfort-show loop, or the lead picks are carrying the rest. Total viewing per subscriber flat or down while rail plays rise. The rail may be shifting plays from other rows instead of adding engagement. This is a gain on the primary metric that doesn't help the business. A missed curator week, or a pick replaced late. Not a metric, but an early warning. A stale or failing pick undermines the "someone picked this" promise, and the hide-if-stale rule would remove the rail entirely. Support tickets mentioning picks that won't play or missing from My List. Qualitative, but it surfaces what the dashboard may miss, especially on devices with thin logging. What to do with them Signals 2 and 7 have hard rules already: pause the device, or hide the rail. Signals 1, 3, and 4 need diagnosis before action, since each has more than one cause. Signals 5 and 6 point at the rail's design, so they feed the decision to expand or hold at week 12 to 14.
- **Likely post-launch decision:** The most likely decision at the week 12-14 gate is hold at M and iterate: keep the rail and email running, fix what the data exposes, and don't move to L yet. It's a judgment, not a forecast, since there's no usage data behind it.  Why hold is the likeliest outcome The evidence will probably be mixed. A weekly editorial rail will likely lift qualified plays for some viewers, but with a few weeks of data and a holdout of modest size, the result is more likely "promising but not conclusive" than a clear win or a clear failure. The win-back half is the least proven. Email-to-reactivation depends on consent, a reactivation flow, and a lapsed segment that hasn't been sized. It's the most likely place for the funnel to leak, and it's the part Tom depends on. The coverage is incomplete. Samsung Tizen 2021+ is excluded until BUG-1042 is fixed, so a full-scale announcement would promise a feature some viewers can't see. The curator is a single point of failure. A few good weeks don't prove the cadence is sustainable, and L would raise the stakes on that. L adds exposure, not learning. The gate criteria (lift is real, playback held, curator reliable) are demanding, and all three are unlikely to be clearly met at once on the first read. What "hold and iterate" would involve Keep the rail and email running at M. Replace weak picks, tighten the quality bar, and tune the email. Fix the biggest funnel leak, probably in reactivation. Extend the holdout and re-read it with more data. Decide on Tizen once BUG-1042 has a fix date. What would change the decision Move up to L if: the holdout shows a clear lift, playback success held in every segment, no pause rule fired, and the curator delivered every week. Fix before continuing if: playback success dropped in any segment, or rail clicks are high while qualified plays are low. Those are the bad signals, and they'd mean the picks or the playback need work first. Stop or rethink if: the rail shows no lift and the email doesn't reactivate anyone. That would suggest curation alone doesn't solve the problem, and the next step is more research on Tom and Priya, not more build.
