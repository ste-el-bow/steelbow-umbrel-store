# Steelbow App Store

A personal Umbrel community app store, based on the official
[`getumbrel/umbrel-community-app-store`](https://github.com/getumbrel/umbrel-community-app-store) template.

## Apps

| App | Version | Source |
| --- | --- | --- |
| OpenTodo | 1.16.0 | [`OpenTodoApp/OpenTodo` → `deploy/umbrel/upstream/opentodo`](https://github.com/OpenTodoApp/OpenTodo/tree/main/deploy/umbrel) |

OpenTodo is a package prepared by the OpenTodo maintainer for the official
Umbrel App Store (submitted as
[`getumbrel/umbrel-apps#6251`](https://github.com/getumbrel/umbrel-apps/pull/6251),
not merged yet). Here it is republished unchanged, except for what a
community store requires:

- app id prefixed with the store id: `opentodo` → `steelbow-opentodo` (folder name, `umbrel-app.yml`);
- `submission` field removed (official-store only);
- `APP_HOST` updated to `steelbow-opentodo_web_1` to match the new app id.

## Adding this store to umbrelOS

In umbrelOS: **App Store → ⚙ / Add App Store**, then enter this repository as
`<github-username>/steelbow-umbrel-store` after pushing it to GitHub.

## Updating OpenTodo

When a new OpenTodo release comes out (or the official store PR merges),
copy the updated `umbrel-app.yml` and `docker-compose.yml` from
`OpenTodoApp/OpenTodo/deploy/umbrel/upstream/opentodo/` into
`steelbow-opentodo/`, apply the three changes above, commit and push.
umbrelOS then offers the update in its UI.
