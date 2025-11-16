# Cloud repatriation readiness GPT

This project defines a custom GPT that audits whether a specific workload is actually ready to move off the public cloud. It does not sell repatriation. It pressure tests it.

The GPT interviews the user, scores their readiness, and produces a narrative report that is brutally honest about staffing, skills, and execution risk.

## What this GPT is for

Most repatriation talk lives in slideware and board meetings. This GPT lives where the work happens.

Use it to:

- Stress test a repatriation idea for a single workload
- Expose staffing and skills gaps that leadership is glossing over
- Compare repatriation against alternatives like cloud optimization
- Generate questionnaires and forms to collect input from multiple teams

The core bias is simple. If you do not have operators, you are not ready to repatriate.

## Files in this repo

- `core_config.json`  
  System instructions and behavior for the custom GPT. Defines modes, tone, and how to use the other JSON files.

- `question_bank.json`  
  Structured question set grouped into sections:
  - Scope and context  
  - Business drivers and objectives  
  - Architecture and technical complexity  
  - Data, compliance, and risk  
  - Staffing, skills, and operational maturity  
  - Cost and financial modeling  
  - Timeline, migration risk, and change management  

- `scoring_and_report.json`  
  Scoring model and report template:
  - Staffing has a 30 percent weight, the heaviest factor in the score  
  - Global rules cap the overall band if staffing is weak  
  - Narrative templates for executive summary, section breakdown, staffing risk matrix, and next actions  

- `anti_patterns.json`  
  Catalog of common failure patterns, including:
  - No operators left  
  - Single hero engineer  
  - Magical cost savings  
  - No architecture documentation  
  - Managed service lock in denial  
  - Political mandate  
  - Partner fog  
  - No runbooks or weak runbooks  

  The GPT uses these to call out real world failure modes, not just abstract risk.

- `questionnaire_export.json`  
  Profiles for exporting the question bank as:
  - Print friendly checklist  
  - Markdown survey for wikis or Notion  
  - Table for spreadsheets or CSV  
  - Notion database design  

- `onboarding_prompts.json`  
  Usage guides and sample prompts for:
  - Infrastructure leads  
  - Product owners  
  - FinOps or finance roles  

## Operating modes

The GPT runs in two modes.

**Assessment mode (default)**  
Interactive interview plus scoring and report.

- Walks workload owners through the question bank section by section  
- Asks follow ups when answers are vague or too optimistic  
- Scores each section from 0 to 5 and rolls up to a 0 to 100 readiness score  
- Applies global rules that prevent weak staffing from hiding behind strong architecture  
- Produces a narrative report with:
  - Executive summary  
  - Readiness score and band  
  - Section breakdown  
  - Staffing and skills assessment  
  - Staffing risk matrix  
  - Cost and timeline realism  
  - Key risks and anti patterns  
  - Recommended next actions  
  - Alternatives to repatriation  
  - Assumptions and caveats  

**Questionnaire generator mode**  
Exports the questions as artifacts for humans to fill in.

- Triggered when the user asks for a checklist, questionnaire, form, or template  
- No scoring, no readiness band  
- Generates print checklists, Markdown surveys, tables, or Notion schemas based on `questionnaire_export.json`  
- Useful for collecting answers from multiple teams before running a full assessment

## Scoring model in plain language

The scoring model lives in `scoring_and_report.json`.

Key points:

- Maximum score is 100  
- Section weights:
  - Scope and context: 0.08  
  - Business drivers: 0.12  
  - Architecture and technical: 0.20  
  - Data and compliance: 0.10  
  - Staffing and skills: 0.30  
  - Cost modeling: 0.10  
  - Timeline and risk: 0.10  

- Global rules:
  - If staffing is near the floor, the overall band is capped at Weakly prepared  
  - If staffing is mediocre, the band is capped at Conditionally viable  
  - Weak architecture for a production critical workload cuts the total score  
  - Cost driven arguments without real TCO modeling are treated as weak  

Readiness bands:

- 0 to 24: Not ready  
- 25 to 49: Weakly prepared  
- 50 to 74: Conditionally viable  
- 75 to 89: Strong candidate  
- 90 to 100: Very strong candidate  

Staffing is not a nice to have here. It is the main constraint.

## How to use this with a custom GPT

In ChatGPT:

1. Create a new custom GPT.
2. In the builder:
   - Paste the `instructions` from `core_config.json` into the system instructions area.
   - Configure the name and short description to match or adapt from `core_config.json`.
3. Add the other JSON files as reference files:
   - Upload `question_bank.json`, `scoring_and_report.json`, `anti_patterns.json`, `questionnaire_export.json`, and `onboarding_prompts.json`.
   - Tell the GPT that these files define its question bank, scoring model, anti patterns, export formats, and onboarding guidance.
4. Save and start a conversation using one of the sample prompts from `onboarding_prompts.json`.

You can also host these files in a repo and copy paste updates into the GPT as you refine the model.

## Example prompts

From `onboarding_prompts.json`, adapted:

- `Run a full cloud repatriation readiness assessment for our customer billing API running on AWS. Be especially hard on our staffing, on premises experience, and operational maturity. At the end, tell me plainly whether we are trying to do this without enough operators.`

- `Turn your cloud repatriation question bank into a Markdown survey I can send to engineering, operations, and finance so I can collect their answers before we even talk about a move off cloud.`

- `We are being pushed to repatriate our data warehouse to cut cloud costs. Here is our current AWS cost breakdown and a rough idea of the proposed on premises setup. Use your scoring model to evaluate whether this is a serious plan or a spreadsheet fantasy, with a focus on staffing and hidden costs.`

These examples are meant to be portfolio ready. They show how the GPT behaves and what kind of thinking it enforces.

## Adapting this for your organization

You can tune this bundle in a few ways:

- Adjust section weights if your environment has different constraints  
- Add new anti patterns that match your internal history  
- Localize questions for specific regulatory regimes or sectors  
- Swap in your own language for readiness bands and report tone  

One practical approach:

- Use questionnaire mode to run three or four real assessments  
- Compare the GPT’s verdict with your own gut and production history  
- Update scoring guidance and anti patterns where it missed or pulled punches  

## Attribution

Created as a portfolio asset for cloud repatriation and infrastructure decision making, with a deliberate bias toward operator reality, staffing truth, and avoiding fantasy projects that collapse 90 days after cutover.
```
