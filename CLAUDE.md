# Working rules

## Resume by yourself after a usage limit (standing rule)

If the user's usage limit runs out mid-task, check every 30 minutes whether it is back, then carry on without waiting to be asked. Claude cannot run while the limit is active, so the checks must be scheduled **before** the limit hits:

1. **At the start of any task likely to take more than a few minutes**, call `create_trigger` twice, bound to this session (the default), with `initiation: "human_schedule"`. Use two hourly schedules 30 minutes apart, avoiding :00 and :30, e.g. `7 * * * *` and `37 * * * *`. Name them "Resume check A" and "Resume check B". Reuse them if this session already has them (`list_triggers`).
2. **Prompt for both:** "Resume check. If the task was cut off, for example by a usage limit, look at git status and the last messages, then continue from where it stopped without repeating finished work. If work is still running, or you are waiting for the user's answer, do nothing and reply in one short line. If the task is finished, delete both resume checks."
3. **During the task**, commit and push finished pieces to the working branch so nothing is lost if the session stops.
4. **When the task is finished**, delete both checks (`delete_trigger`) before the final message, because each check uses some of the limit.

Skip this for quick questions and small edits. A check only resumes work the user already asked for: never start new work, buy credits or approve anything on the user's behalf. If the scheduling tools are missing or refuse, tell the user that automatic resume is off for this task.
