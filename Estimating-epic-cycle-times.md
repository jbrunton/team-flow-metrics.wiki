When getting started with flow metrics, it's quite common for a team to use epics merely as containers for stories, and not to move epics through a workflow at all – i.e. completed epics have never been moved into In Progress or Done status categories.

To help estimate the cycle times for such epics, you can use a function to infer epic cycle times based on the transitions of the stories they contain (from the start time of the first started story to the completion date of the last completed story). An example configuration looks like this:

```javascript
/** @typedef { import('./config').MetricsConfig } MetricsConfig */

const { DateTime } = require('luxon');
const { applyStoryCycleTimeStrategy } = require("./config/cycle_time_strategies");

/** @type {MetricsConfig} */
module.exports = {
  sync: {
    issue: {
      beforeSave: (issues, repo) => {
        // This function will change any epic which has had stories transitioned, but which hasn't
        // been touched in 60 days, to have status Closed, statusCategory Done.
        const applyTimeout = (parent) => {
          if (parent.statusCategory === "Done" || !parent.lastTransition) return;
          const dateDiff = DateTime.local().diff(parent.lastTransition).as('days');
          if (dateDiff >= 60) {
            console.log(
              `Done timeout hit for ${parent.key}, overriding status to Done`
            );
            parent.status = "Closed";
            parent.statusCategory = "Done";
          }
        };

        // You can specify a filter to exclude certain issues from calculations. This is helpful if
        // someone has conducted some Jira admin and closed out stories as e.g. "Won't Do" at some
        // point since the epic was considered to be "done".
        const excludeWontDo = (child) => child.resolution !== "Won't Do";

        // applyStoryCycleTimeStrategy will update all epics to have the start time of the first
        // started issue, the completion time of the last completed issue, and the lastTransition
        // time of the last transitioned issue. Note that it will only used dates from child issues
        // for which the filter predicate holds true.
        applyStoryCycleTimeStrategy({
          issueCollection: issues,
          filter: excludeWontDo,
          beforeUpdateCycleTime: applyTimeout
        })
      }
    }
  }
}
```