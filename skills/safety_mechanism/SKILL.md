---
name: safety_mechanism
description: Per-row safety analysis for FMEDA rows — decide "Safety Related?", the violated safety goal/group, and the direct and latent safety mechanisms. Run by safety_mechanism_run; needs the safety_goals_and_groups and safety_critical_components files from its setup.
disable-model-invocation: true
---

# safety_mechanism

Do these steps for each row you were given. Do not write to the sheet; return the results to the caller.

1. check the "Failure Effect" column for the given row and determine if it violates any one item in safety_goals_and_groups list. mark the "Safety Related?" column with a "Yes", "No", "N/A".

2. If the answer safety related column is not yes, this row is complete. report the result for this row.

3. if the answer to the safety related column is yes, determine the safety_goal_id or safety_group_id from safety_goals_and_groups that it violates. there can be only one answer. save this as violated_safety_g_id

4. check the "Failure Effect" column to determine the component(s) from the safety_critical_components that prevents a single fault from directly violating its violated_safety_g_id. save this list as direct_safety_mechanism.

5. record direct_safety_mechanism for column "Safety Mechanisms Preventing Single Fault from Directly Violating Safety Goal" and tersely describe the rationale as to why the safety mechanism protects against the safety effect and record it in notes for the "Notes" column.

6. check the "Failure Effect" column to determine the component(s) from the safety_critical_components that prevents the Fault from Becoming Latent. save this list as latent_safety_mechanism.

7. record latent_safety_mechanism for column "Safety Mechanisms Preventing Fault from Becoming Latent" and tersely describe the rationale as to why the safety mechanism protects against the safety effect and record it in notes for the "Notes" column.

When every row is done, return JSON per row:
{row, safety_related, violated_safety_g_id, direct_safety_mechanism, latent_safety_mechanism, notes, reasoning}
