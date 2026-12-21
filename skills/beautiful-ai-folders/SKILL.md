---
name: beautiful-ai-folders
description: Organize Beautiful.ai presentations and Team Library resources in folders, inspect folder permissions and inherited sharing, and share folders with workspace teammates. Use for folder creation, moves, renaming, deletion or access questions.
---

# Folders and access

Presentation folders organize ordinary decks. Team Library folders hold Shared Slides and Slide Templates together, Team Assets, or Team Presentation Templates. A presentation folder accepts `presentation`; it cannot also hold Team Library resource types. Publishing a deck as a Team Presentation Template is a separate action, covered by the Team Presentation Templates skill (`beautiful-ai://skills/team-presentation-templates`). Moving an ordinary deck into a presentation folder does not publish it as a template.

## Find the destination

Use `list_workspace_resource_folders` for both presentation and Team Library folders. Filter `resourceType` when the user is organizing one kind of content. Without `folderId`, it lists accessible folders; with it, `folders` contains the selected folder and readable immediate subfolders, and `resources` contains only the selected folder's direct readable contents. Inspect subfolders separately. Match both the name and parent when names repeat; do not guess a folder ID.

`create_workspace_resource_folder` creates a folder, optionally with `parentFolderId`; its types must fit its parent. New folders include the creator and inherit their parent's access. Slide folders always accept both `slide` and `slideTemplate`. Creation needs the workspace's folder creation permission and parent write access. `delete_workspace_resource_folder` accepts only empty folders: move or remove their contents and handle subfolders explicitly first. All Team Members cannot be renamed, deleted or have its access changed here.

## Understand permissions and groups

Folder membership gives access to its resources. Adding a resource can share it with the folder's audience; removing it can take that access away. A person may still have access through another folder, a direct grant or their workspace role. Moving content is therefore also an access change.

Each folder reports effective `permissions`: `read.object` allows inspection, `write.object` allows renaming and resource membership changes, and `write.permissions` allows sharing changes. The caller also needs permission to change each resource's access. Team Library management requires the workspace's Team Resources permission and destination folder write access; ordinary presentation folders follow their own folder permissions. Workspace owners and librarians have implicit Team Library access, while members and guests are read-only there. Presentation folders require membership even for workspace owners. Workspace action permissions alone do not establish folder access. Sharing presentation folders with others requires Team Resources availability; private presentation folders can be used without it.

`access` lists direct sharing subjects; `inheritedAccess` lists ancestor sharing with a `sourceFolderId`. A null value means sharing could not be fully inspected, not that nobody has access. Inherited sharing changes at its source folder, not at the child.

Workspace groups collect users, including role groups and custom groups; sharing with a group includes its members. Folders also have internal groups that connect parent and child access. Those internal groups are not sharing targets and are excluded from the access list. Existing group sharing is visible for inspection, but group discovery, creation, membership changes and folder sharing changes for groups are unavailable here. Direct the user to Beautiful.ai for those changes; do not substitute a list of individual members for a requested group grant.

## Share or organize

- For individual teammates, use `find_workspace_users` and the returned `uid` as `subjectId`, with `subjectType: "user"` in `access.add` or `access.remove` on `update_workspace_resource_folder`. Disambiguate names before changing access. Removing a direct grant does not remove inherited or group access, and a folder must retain at least one member or group.
- For existing resources, use `resources.add` or `resources.remove`, with the backing presentation, slide or asset ID and its `resourceType`, not the workspace-resource row ID. Find decks with `find_presentations`; use `resourceType: "presentation"` to move them into presentation folders.
- For each presentation in `resources.add`, set `permission: "view"` or `"edit"` for the destination folder’s audience. Shared destinations require an explicit choice: ask the user if unspecified. Private folders default to edit. Team Library additions do not accept this field. Other grants may still give someone broader access.
- Adding a resource moves its membership within that top-level folder tree and retains memberships in other trees. Inspect the destination audience first. Removal only removes that folder membership and its grant; it does not delete the resource.
- Change folder access and resource membership in separate requests. If the user requests both, establish the intended folder audience, inspect it, then move the resources. The tool rejects a request that combines those changes.
- `publish_team_asset`, `publish_team_slide` and `convert_presentation_to_team_template` accept `folderIds` to create resources in chosen folders. Omit them for All Team Members. Choose at most one destination per top-level tree. To organize a newly created ordinary deck, add the returned presentation ID to its destination with `update_workspace_resource_folder`.

Updates can include a rename alongside an access or membership change, but writes are sequential and do not roll back. After a partial failure or ambiguous timeout, list the folder, its access and affected resources before retrying only the unfinished changes. After an ambiguous creation result, list folders before creating another, to avoid duplicates. Report any unfinished work clearly.
