# bridge-registry

The project registry for [the Bridge](https://github.com/joevaughan/bridge).

`registry.yaml` tells the Bridge hub which projects exist, which workspace
each belongs to, its colour on the map, and which folders on which hosts
belong to it. The hub on fawkes reads the file from this repo every five
minutes, so a commit to `main` is all it takes to change the map.

## Editing

- **Add a project:** append an entry under `projects`. Appending keeps every
  existing cluster where it is; the new one takes the next slot.
- **Move a cluster:** reorder the entries. The order of `projects` is the
  order of slots on the map.
- **Attach a folder:** add `{ host: <fyre|pyra|feng>, path: <folder> }` to the
  project's `paths`. Any session whose working folder is inside it joins the
  project, with no need for `bridge-session`. Quote Windows paths with single
  quotes.
- **A session can also name its project directly:** `bridge-session <id> <role>`
  matches on the project `id`, whatever folder it runs in.

The file's header comment lists the rules. The full specification is
`docs/PHASE1.md`, section 1, in `joevaughan/bridge`.

## If an edit is wrong

The hub rejects a file that fails validation, keeps the last good one, and
shows the error in the header of the Bridge screen and at
`http://fawkes.8ty20.net:8700/api/registry` (the `error` field).

## Later

Project manifests and templates (Phase 2 onwards) will live in this repo too.
