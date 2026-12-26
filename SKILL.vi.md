# Propagate linked state changes across a package

## Build the state ledger before editing

- List every settled fact the task touches before you edit any file. Include each status, count, version, destination, pointer, file name and governing rule.

- Name one canonical source for each fact and record the value that source currently proves. Treat a value remembered from an earlier turn or copied in another file as unproven until it matches that source.

- Search the whole package for each fact and for its old values, old names and likely wording variants. Search the entry file, indexes, summaries and appendices as well as the file you plan to edit.

- Classify every location found before you give it a disposition. Name it as the live canonical source, a live copy readers rely on now, a restart or package copy the task names, a shared room or snapshot taken for a review at a point in time, a closed or historical record, or an intermediate process artifact. Record the evidence for the class, such as the user naming that destination, the task being about that package, or the task that owns it being closed.

- Record every location found and give each one a disposition before editing. Mark it for update, already correct, intentionally historical with the date that makes it historical, out of scope as a snapshot or closed record to leave untouched, or intermediate material to keep out of the shared destination.

- Enumerate every finding from a review, gate or external check in the same ledger. Do not fix a subset silently and leave the rest unmentioned.

## Update every live copy in scope or explain why it stays

- Apply the settled value to every location marked for update in the same task. A correction is not complete while another live copy still states the old status, count, version or destination.

- Treat a linked mention as a reason to check a location, not as permission to write to it. Do not add or update files in a shared room, snapshot or closed record the user did not name and the task is not about. A linked update goes to the live source and to any live restart or package copy in scope, and nowhere else by default.

- Leave a closed record untouched when later linked updates arrive. It is history once its task closes, so updating it rewrites the record instead of keeping the live state consistent.

- When a shared room or package is in scope, replace its current or after file in place. Do not add intermediate, process or change note files there unless the package manifest requires them, and keep working material in the working area. Remove intermediates already placed there only after explicit confirmation from the user.

- When you cannot tell whether a shared destination is a live copy or a point in time snapshot, and writing there would add files or widen the task, leave it untouched and report it as an excluded location for the user to decide. Do not resolve that doubt by uploading.

- Resolve every pointer you touch to a file or section that exists now. Remove or replace a pointer to a deleted index, folder or document instead of leaving it for the next reader.

- Recompute each count from a fresh listing of the items counted. Do not carry a count forward from a summary, and do not mix two counting methods in one total.

- Check that one destination governs each kind of new material. When two files name different destinations for the same thing, settle which one is current and update the other before delivery.

- Keep a historical statement only when its wording makes the date and the superseding state clear to a reader who meets it first.

## Rescan the whole surface after the last edit

- Run the searches again after the final edit, in a separate step from the edits themselves. Search for the old values and old names as well as the new ones.

- Read the entry file and follow its pointers as a cold reader would. Confirm that a reader starting there reaches the current destination, the current version and every part the package claims to contain.

- Compare the ledger against the rescanned package location by location. Every location must now be updated, already correct, clearly historical, or recorded as an untouched snapshot or closed record, with none left undispositioned.

- Compare the file list of each shared destination you touched against its list before the task. Confirm that no intermediate or process file was added there and that no file was added to a destination marked out of scope.

- Report any location you could not check or could not update, with the reason it remains open. Do not report the package as consistent while a known live copy still disagrees.

## Present the closure plainly

- State what changed, which files carried the same fact and what the rescan found. Name any finding that remains open instead of folding it into a general success claim.

- List snapshot and closed locations you deliberately left untouched separately from stale live copies, with the date or closure that makes them history. A snapshot that now differs from the live source is not a stale copy to fix.

- Quote counts, versions and statuses only from the post-edit rescan. A number checked before the last edit is not evidence about the delivered package.

## Available connectors

- [Google Drive](/opt/hatch/connectors/google_drive/CONNECTOR.md) for finding the current copies of a shared package and saving the corrected files.

- [Google Docs](/opt/hatch/connectors/google_docs/CONNECTOR.md) for reading and editing a shared document in place when that preserves its collaboration features.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Keep one canonical status file and make every other file point to it instead of restating the status. Fewer copies means fewer places for the next correction to miss.

- Ask a clean conversation or an independent reviewer to tour the finished package from its entry file when the package exists so a fresh reader can continue from it. Their stumbling points are the test the package was built to pass.
