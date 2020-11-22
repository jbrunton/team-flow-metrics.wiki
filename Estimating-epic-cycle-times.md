When getting started with flow metrics, it's quite common for a team to use epics merely as containers for stories, and not to move epics through a workflow at all – i.e. completed epics have never been moved into In Progress or Done status categories.

To help estimate the cycle times for such epics, there are some environment variables which can be set to infer epic cycle times based on the transitions of the stories they contain (from the start time of the first started story to the completion date of the last completed story). These variables are:

* `EPIC_CYCLE_TIME_STRATEGY` – if set to `STORIES`, will estimate epic cycle times based on the transitions of stories in the epic.
* `EPIC_CYCLE_TIME_DONE_TIMEOUT` – if set, will assume any epics in which no stories have been transitioned within
* `EPIC_CYCLE_TIME_DONE_TIMEOUT` days is done. For example, if set to `60`, then any epics for which all child stories have not been updated within 60 days will be assumed to be done.
* `EPIC_CYCLE_TIME_DONE_TIMEOUT_STATUS` – the done status to set epics to if the timeout is reached.
* `EPIC_CYCLE_TIME_EXCL_RESOLUTIONS` – exclude stories with these resolutions from cycle time calculations. This is helpful if someone has conducted some degree of Jira admin and closed out stories as e.g. "Won't Fix" at some point since the epic was "done".

For example:
```bash
EPIC_CYCLE_TIME_STRATEGY=STORIES
EPIC_CYCLE_TIME_DONE_TIMEOUT=60
EPIC_CYCLE_TIME_DONE_TIMEOUT_STATUS=Done
EPIC_CYCLE_TIME_EXCL_RESOLUTIONS="Won't Do,Duplicate,Cannot Reproduce"
```
