# Triage Labels

The engineering skills use five canonical triage roles as GitHub issue
labels. The first four belong to the `triage` group, while `wontfix` is an
`outcome`-group label that triage sets when closing an issue as not planned.

Follow
[Triage an issue](https://github.com/flyingnobita/dotfiles/blob/main/llm-common/PROJECT_MANAGEMENT.md#triage-an-issue)
(private repository; deployed copy at `~/llm-common/PROJECT_MANAGEMENT.md`) for
the full type, priority, size and state-to-`status:` rules. However,
`flyingnobita/llml` has no Kaneo board and none of the `status:`, `priority:`,
`size:`, `chore` or `needs-info` labels: apply only labels that already exist
in this repository, and do not create new labels.

| Canonical role    | GitHub label      | Group     | Meaning                                    |
| ----------------- | ----------------- | --------- | ------------------------------------------ |
| `needs-triage`    | `needs-triage`    | `triage`  | Needs maintainer evaluation                |
| `needs-info`      | (none)            | `triage`  | Needs more information (label not in repo) |
| `ready-for-agent` | `ready-for-agent` | `triage`  | Ready for an agent                         |
| `ready-for-human` | `ready-for-human` | `triage`  | Needs human implementation                 |
| `wontfix`         | `wontfix`         | `outcome` | Will not be actioned                       |
