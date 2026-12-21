---
name: safety_mechanism_run
description: Run the safety_mechanism analysis over a range of FMEDA rows — one-time setup (goals, netlist, safety-critical components), per-row analysis in subagents (max 8 at a time), one sheet write, then the review artifact.
disable-model-invocation: true
argument-hint: "<rows, e.g. 120-180>"
---

# safety_mechanism_run

Rows: $ARGUMENTS

## Start
0. Ask the user for the location of the project folder, and for the FMEDA sheet (link + tab) the rows are in. Do not continue until they answer. All files below are saved in that project folder.

## Setup (once)
1. confidently create a list from the safety goals of the system. the list contains the mappings of safety goal ids (safety_goal_id) + safety group ids (safety_group_id). safety goal ids can go into safety group ids that all start with the prefix SG_xx or SR_xx. save it as a file named safety_goals_and_groups.

2. find the written list of the entire netlist and components of the system in the project folder (example: `<project folder>/system_netlist_full.txt`). Prefer the full text netlist (`*netlist_full.txt`); ignore backups and old copies (`.prev`, `.bak`, dated files). If there is no clear single netlist, list the candidates and ask me which one to use. save it as a file name system_netlist in the project folder.

3. Ask me which Google Sheet + tab holds the Safety Mechanisms list (usually the "Safety Mechanisms" tab of the FMEDA workbook) and read it. Build safety_critical_components with one item per safety mechanism ID from that tab (each item is called a safety_mechanism), and trace each one in system_netlist to the parts that carry it out:
   - chip-level IDs by prefix: SM_MCU_* → MCU, SM_PMIC_* → PMIC (+ its fail-safe output delay and buffer parts), SM_PACKMON_* → pack monitor;
   - board-level IDs (SM_PWR-CTRL, SM_HVIL, SM_VREG, SM_DI, SM_CAN, SM_HV-*, SM_PACK_OC, SM_SYS_COMMS …) → the circuit that does the check, found in the netlist (include the MCU when it reads the result);
   - mechanisms that live on another board (e.g. SM_CELLMON_*, module thermistors, humidity sensor) → mark off-board and list the on-board path that sees them (isolated daisy-chain link + MCU);
   - classification-only IDs (SMS_NA_001, SM_SYS_MPF) → no parts.
   Record per item: detection, reaction, SPF/LF coverage, implemented (YES/NO/N/A), a firmware-assumed flag (its notes say "assumed"), the off-board flag, circuit, sheets and parts. Only implemented = YES mechanisms may be named on a row. Show me a summary table by ID family and ask me to verify it. Do not continue until I have verified it.

4. filter the parts of all implemented safety mechanisms out of the system_netlist into a new list called non_safety_critical_components

## Per row
5. Split the rows into batches of ~10 rows. For each batch, start one subagent (Agent tool). Run at most 8 subagents at a time; when one finishes, start the next batch until all batches are done. Give each subagent:
   - its row numbers and the FMEDA sheet (link + tab)
   - the paths to safety_goals_and_groups, safety_critical_components and non_safety_critical_components in the project folder
   - this instruction: "Read ~/.claude/skills/safety_mechanism/SKILL.md and follow it for each row. Do NOT write to the sheet. Return JSON per row:
     {row, safety_related, violated_safety_g_id, direct_safety_mechanism, latent_safety_mechanism, notes, reasoning}"

6. Combine all subagent results into results.json in the project folder. Re-run any batch that failed or returned incomplete rows.

## Finish (once)
7. Write all rows to the sheet in one payload write: "Safety Related?", "Affected Safety Mechanism / Goal(s)" (the violated_safety_g_id), "Safety Mechanisms Preventing Single Fault from Directly Violating Safety Goal", "Safety Mechanisms Preventing Fault from Becoming Latent", and upsert the rationale into "Notes". Goal and mechanism columns are filled only on "Yes" rows; a "Yes" row with no latent mechanism gets "---".

8. generate a claude artifact:
Must contain, nothing more:
- One section per row, in sheet order (no grouping). Per row: the Failure Effect and an answer table (C E F H J O U).
- Per row, the reasoning as one card per safety mechanism it uses (J and O), instead of per-row reasoning text. Each card: mechanism ID; tag "J · single-point here" or "O · latent here"; SPF and LF coverage from the Safety Mechanisms tab; a plain-language explanation; the tab's notes as bullets; the source; "also used on rows …".
- Rows that are not safety related get one card per assumption cited in their note instead (ID, category, text, "also cited on rows …"); mark assumptions not yet on the Assumptions tab as proposed.
- "Sign-off needed" box on my judgment calls (new assumption, first use of a rule).
- Per row: Reviewed tick + Needs-further-review flag; note box shows ONLY when flagged. Saved in the artifact db (`reviews/r<row>`, `followups/r<row>`).
- No panels, bulk buttons or extras.

Rules:
- Build the page straight from results.json; don't run the lint or reference-project compare scripts first.
- Build and publish the page before the step 7 write, so the user can review first.
- I choose every answer; the user reviews and signs off.
- After publishing, the proposal changes only on the user's decision; my later findings go in a "corrections" box.
- Read db `reviews` / `followups` before discussing or writing.
- Verify by opening the published page, not a local JS engine.
