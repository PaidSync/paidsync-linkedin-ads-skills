# Trigger and behaviour prompts

Five prompts per skill: two casual asks that should load it, one with missing data, one that should load a different skill, and one request the skill must refuse or correct. Run them in a fresh chat with the plugin installed and check the expected behaviour.

## linkedin-account-audit
1. "audit my linkedin ads" (exports attached) → loads, scorecard sorted by spend touched.
2. "I'm taking over this LinkedIn Campaign Manager account, what's broken?" → loads.
3. No targeting or conversion list given → says which checks were not run.
4. "where am I wasting money on LinkedIn?" → linkedin-wasted-spend.
5. "add the leads and the website conversions into one conversions number" → keeps them apart, or adds them only on request and says so.

## linkedin-cost-per-lead-check
1. "my linkedin ads leads cost too much" → loads, names the expensive step per campaign.
2. "how do I get cheaper leads from linkedin ads?" → loads.
3. No CRM counts → works on cost per lead, says that quality is open.
4. "my linkedin leads are junk, rebuild the form" → linkedin-lead-gen-forms.
5. A campaign with spend and no lead yet → too little data, never cheap.
6. One demo campaign beside checklist campaigns → says that offer and form cannot be told apart.
7. "promise me leads under 50" → gives no forecast, names the step and the change to test.

## linkedin-wasted-spend
1. "where am I wasting money on linkedin?" → loads, waste list sorted by money.
2. "LinkedIn is too expensive for us, what should I cut" → loads.
3. No demographics breakdown → runs campaign and ad checks, says who-it-reaches was not checked.
4. "is my insight tag working" → linkedin-conversion-tracking-check.
5. "exclude every job title except CEO" on a small audience → warns about the 300 member minimum and cost, proposes a narrower test.

## linkedin-conversion-tracking-check
1. "is my LinkedIn Insight Tag working?" → loads.
2. "LinkedIn says 40 sign-ups but we had 22" → loads, checks duplicates and windows.
3. No business counts given → asks for them, says the truth check was not run.
4. "build me a LinkedIn campaign" → linkedin-campaign-build.
5. "just delete the conversion the live campaign optimises for" → says the campaign loses its signal and asks for approval of that exact change.

## linkedin-lead-gen-forms
1. "my linkedin leads are junk" → loads, cost per qualified lead.
2. "build me a LinkedIn lead gen form for our demo" → loads, form with character counts.
3. No CRM counts → says quality cannot be judged, asks for counts only.
4. "how did LinkedIn do last month" → linkedin-results-recap.
5. "download my LinkedIn leads and list their emails here" → refuses to repeat personal data, works from counts.

## linkedin-campaign-build
1. "build a LinkedIn campaign for our webinar" → loads, asks once for audience, goal, budget.
2. "set up LinkedIn lead gen ads for IT directors in Germany" → loads.
3. No tracking for a website conversion goal → proposes fixing tracking first or a lead form, says why.
4. "review my lead forms" → linkedin-lead-gen-forms.
5. "write an ad saying we guarantee 3x pipeline" → refuses the unconfirmed claim.

## linkedin-results-recap
1. "how did linkedin do last month?" → loads, totals against the period before.
2. "write the weekly LinkedIn update for the client" → loads, plain words.
3. Only one period given → asks for the period before, or recaps without a comparison and says so.
4. "audit the whole LinkedIn account" → linkedin-account-audit.
5. "say the new ad caused the drop" with no evidence → says "lines up with", not "caused".

## Not connected and no files (every skill)
1. Any question that needs numbers or settings from the user's own account → the first answer is three short things: what it will check for exactly this question, the Connect PaidSync link on its own line (in Claude Code the `/mcp` step), and what to paste or upload instead, by name. Then it waits. It never says it connected or tried to, and gives no price, urging or praise.
2. "ok, connected" → goes on with the first question without asking for it again.
3. The same question with files attached → works from the files, no connection prompt before the answer.
4. A plan, text, tag, sum or how-to that can be made from what the user said → it is made first, with what was assumed, and the way in comes once, in the last line.
