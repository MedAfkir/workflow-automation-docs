---
title: Dependencies
---

A task starts once every task it depends on has finished. Most of the time you won't write that down at all: a task without `dependsOn` waits for the one declared just above it, so your list runs top to bottom, the way you read it.

That's fine until two things don't need each other. In the morning-issues workflow, checking GitHub's status page has nothing to do with fetching the issues, so there's no reason to make one wait for the other.

```yaml title="morning-issues.yaml"
namespace: demo
key: morning-issues
tasks:
  # runs first
  - id: fetch
    type: io.workflowplatform.builtin.Http
    config:
      url: "https://api.github.com/repos/acme/shop/issues"

  # starts right away, next to fetch
  - id: status
    type: io.workflowplatform.builtin.Http
    dependsOn: []
    config:
      url: "https://www.githubstatus.com/api/v2/status.json"

  # waits for both
  - id: report
    type: io.workflowplatform.builtin.Log
    dependsOn: [fetch, status]
    config:
      message: "Morning report for acme/shop is ready"
```

## Three ways to say it

There's only one property, and it reads three ways.

| You write | The task starts |
|---|---|
| nothing | after the task declared above it |
| `dependsOn: []` | right away |
| `dependsOn: [a, b]` | once `a` and `b` have both finished |

_A task can only depend on tasks in the same workflow. Name one that doesn't exist, or close a loop, and the editor flags it as you type; the engine won't publish it either._

## Running things side by side

I'd reach for `dependsOn: []` whenever a task talks to a different system than its neighbours. Two calls to unrelated APIs gain nothing from queuing, and you'll see it in the execution's graph: both tasks run at the same time.

## Waiting for several tasks

List them all. `report` waits for `fetch` and `status`, whichever finishes last, and the order you list them in doesn't matter.

An empty list means nothing, not everything. If a task should wait for every task above it, name each one.

I won't get into how tasks pass data to each other here. That's what the next chapter is for.
