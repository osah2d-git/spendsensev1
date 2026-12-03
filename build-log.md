# Build log

One entry per work session. Record what we asked for, what was built, decisions, tests, problems and the next step.
Prompts and agent interactions here feed the article.

### 21 Nov 2026 | M0, M1 and M2 first version
- Who: David, with Claude (claude.ai)
- Asked for: fill in the build-kit spec from our proposal, then build a first working version
- Built: Streamlit app; CSV loader with checks; merchant rules; Transfers and Money-in handling; totals, chart,
  month-over-month, optional income share and savings rate; saving suggestion calculated in code; Claude for
  unplaced merchants and insights, with a number check and advice filter; made-up sample data with planted answers;
  17 automated tests
- Decisions and why:
  - Income is typed in by the user, not read from deposits: deposits mix pay, refunds and transfers.
  - Card payments and own-account transfers are excluded so spending is not counted twice across banks.
  - Claude never receives transactions or the income amount, only merchant names or totals and percentages.
- Tests a person clicked through and passed: 1, 2, 3, 6, 7, 8, 9, 10 (automated browser run)
- Known problems: insight wording not yet tested with a real API key (tests 4 and 5)
- Next step: add the API key to .env, run tests 4 and 5, then M3 edge cases with real-looking bank exports

### 22 Nov 2026 | Fixes from David's first real test
- Who: David, with Claude (claude.ai)
- Problems found: (1) AI insights always "unavailable"; (2) almost every transaction categorized as "Money in (ignored)"
- Causes: (1) the app hid the real error, so we could not tell whether the key, credit or model was the problem;
  (2) the uploaded credit-card export shows purchases as positive numbers, while SpendSense assumed negative = spending
- Fixes: the AI notice now shows the reason and a Retry button; the loader detects positive-purchase files and flips
  them (with a per-file override), and reads Debit/Credit columns, headerless files and other column names
- Also: Scotiabank exports give unsigned amounts plus a "Type of Transaction" (Debit/Credit) column; the loader now uses it
- Tests: 25 automated checks pass; positive-purchase card file checked in the browser
- Next step: add the API key in Streamlit Secrets, read the reason shown if insights still fail, run tests 4 and 5

### 24 Nov 2026 | AI reliability and better categories
- Who: David, with Claude (claude.ai)
- Problems found: (1) AI categories failed with "Reason: unknown"; (2) AI insights sometimes failed with "not in the
  expected format" and worked after Retry; (3) many real transactions unplaced, including Walmart, Amazon, Dollarama
  and restaurants
- Causes: (1) real files have many unknown merchants, so Claude's single long answer was cut off and could not be
  read, and that failure was not reported; (2) Claude sometimes wrapped its JSON in extra text; (3) the merchant rules
  were a short starter list, and "Walmart" was filed under Groceries
- Fixes: both AI jobs now use a forced tool call with a JSON schema (structured output); categories go in batches of
  60; about 600 merchant patterns for Canadian chains, card-processor prefixes (TST*, DD *, SQ *) and food words; Walmart,
  Amazon and Dollarama are Shopping; new Travel category; "Other" became Miscellaneous, which also holds anything
  neither the rules nor Claude could place; the page shows the share placed by rules, by Claude and not at all
- Bugs found while testing the rules: SHAW (the cable company) matched SHAWARMA, ESSO (gas) matched ESPRESSO,
  RENT matched RENT-A-CAR, and SEND E-TFR was treated as a transfer between own accounts; all fixed with word
  boundaries and rule order
- Tests: 27 automated checks pass; rules place 166/167 sample merchants (scripts/rule_coverage.py); the AI path was
  checked against a simulated Claude API
- Next step: try real files again with the API key and note the share placed by rules vs Claude

### 29 Nov 2026 | AI tests on the live app, and a ranking fix
- Who: David, with Claude (claude.ai)
- Tests 4 and 5 run on the live app with Priya's sample data. Test 5 passed. Test 4 passed on numbers (every figure
  matched), but one insight called Dining Out "your biggest category" when Housing ($1,650.00) was larger
- Cause: the number check verifies figures, not claims; Claude compared the categories itself and got it wrong
- Fix: rankings (largest category, largest dollar and percent increase) are now calculated in code and sent to Claude,
  the prompt tells Claude to use them, and a new check hides any insight whose ranking claim names the wrong category
- Tests: 28 automated checks pass, including the exact wrong sentence from the live app

### 1 Dec 2026 | Ranking fix confirmed
- Test 4 re-run on the live app with Priya's sample data: Housing named the biggest category ($1,650.00), Dining Out
  the largest dollar increase ($181.75) and Transport the largest percentage increase (52.6%); every figure matched

### 1 Dec 2026 | Logo and brand colour
- Added the team's logo mark (S with an upward arrow) to the app header, sidebar and browser tab, with the tagline
  "Your money, smarter"; logo files in `assets/`
- Set the app's accent colour to the logo green (#2E8B3E) in `.streamlit/config.toml`; chart bars and the
  suggestion card use the same green
- Tests: 28 automated checks pass; app checked in a browser with the logo showing

### 1 Dec 2026 | README screenshots and logo credit
- New screenshots with the logo: the results page for Priya, the category review table (one AI-suggested item) and
  the error messages for three bad files
- The live app's browser pane only captures about 800 pixels wide, so the screenshots were taken from a local copy of
  the same code at full resolution. Claude's insights and suggestion text in them are its actual output from the live
  app on 1 Dec 2026 (Priya's sample data, $2,000 bi-weekly pay), replayed in the local copy
- README: logo credit added (concepts generated with Google Gemini) to the Brand section and the AI-use disclosure

### 2 Dec 2026 | README: removed PRD.md references
- PRD.md was the spec file the build kit suggested committing. The spec stayed in the build kit, so the file was
  never added, but the README and a test-file comment still pointed to it
- README now says where the ten acceptance tests came from and who ran them (Claude, in an automated browser for
  tests 1-3 and 6-10, and on the live app for tests 4 and 5), lists them in order, and notes the full-refund
  workaround under known limitations
- Tests: 28 automated checks re-run and passing on 2 Dec 2026

### 3 Dec 2026 | Article and video links
- README now links the live app, the published Substack article and the demo video
- README: team contributions table filled in from each member's role, including their proposal sections
