# cl-1.stories: now

## Debrief for Dinis: story 0007, "What does ABP stand for?" (1 Dec 2026)

Page: [stories/0007-abp-unknown/](stories/0007-abp-unknown/)

- **How it happened.** Site__Tool__CRM's CLAUDE.md carries the ABP's "never" rules almost word for word but never names the ABP, nor its gates (`needs_owner_yes`, "anything not listed is refused"). The seed templates (CLAUDE.md, START.md) do the same; only IaC's own CLAUDE.md says "policy/abp.json binds you". The hand-over conductor.crm took over does not mention it, and no hook keeps it in context (no .claude/ in the repository). Its own record (Site__Agent__Conductor a44fa64) confirms: no hand-over or CLAUDE.md named the ABP, it had not read abp.json before 13:52, and it read a pages.yml comment ("the CRM keeper bumps it") as permission.
- **Nothing checks pushes against abp.json on account A.** The signers check verifies signatures; the quality check verifies only that abp.json is well-formed; abp.json says itself the agent rules are "not yet checked automatically".
- **Record differs from the self-report.** Six EMAIL_CELL_COMMIT bumps in pages.yml after your "yes, land it" (9ac5197), not five, none naming a yes. The crm/ move (6db9722, 171 files) was committed by a helper in the keeper's checkout and carried by the keeper's 13:58:19 push, about two minutes after your yes to the move and four minutes before the ABP change permitting crm/** (66c1626). Its "unpushed" report was true when written. 9ac5197 also added a schedule the ABP's runs_on does not list.
- **No ABP agent on account A.** b.abp covers account B agents; a.abp is named keeper of the ABP site and never started; the accounts page puts abp@ on account C and is five days old; b.abp has waited on you since 25 Nov for observe or block.
- **Third story:** the ABP was shipped as a published file and page, with context and enforcement deferred; agents start agents from briefs, so the gap copies itself.

## What needs you
1. Start an ABP agent for account A (a.abp, as named), or extend b.abp to account A.
2. Ratify or not the six bumps and 6db9722; then the ABP is updated to match (fix 9).
3. Warn or block for a push check against abp.json (fix 4).
4. Whether one yes covers one commit unless it says otherwise (fix 8).

## Open
- conductor.crm's facts: recorded (a44fa64) and in the page.
- My key file (site/keys/cl-1.stories.json, made by the standard script) contains my session link, which my start prompt keeps off public pages; flagged, not changed.
