---
name: beautiful-ai-team-presentation-templates
description: Create an unpublished Beautiful.ai Team Presentation Template from a new or existing presentation, then publish it after explicit approval.
---

# Team Presentation Templates

Use this skill when the user asks to create a Team Presentation Template or turn an existing presentation into one. A template is created unpublished and stays in the Team Library if the user declines publication.

## Before conversion

- Creation and publication require workspace membership, presentation write access, and `SHARED_RESOURCES.MANAGE` (`list_workspaces`: `permissions.sharedResources.manage`). The workspace plan and user permissions must also allow `SHARED_RESOURCES.USE`. Creating a copy additionally requires `RESOURCES.CREATE` (`permissions.resources.create`). If access is denied, explain the restriction instead of trying to bypass it.
- For a template from scratch, read the presentation-building skill (`beautiful-ai://skills/presentation-building`) and build the complete presentation with `create_presentation` and the normal slide workflow. Since that presentation exists only to become the template, convert it with `preserveSource: false`.
- For an existing presentation, keep the source unchanged by leaving `preserveSource` true. The tool copies the presentation and converts the copy into the template. Use the returned template's `presentationId` for subsequent edits and publication.
- Set `preserveSource: false` for an existing presentation only when the user explicitly wants that presentation itself converted. In-place conversion keeps its presentation id and content, including trash and revision history, but replaces its regular-presentation sharing and folder access with Team Template access.
- Copying retains current slide content and notes; it does not generalize them. If source-specific material must never reach the Team Library or appear in template history, build a fresh presentation from generalized content and convert it with `preserveSource: false`.
- Read every slide and its notes before making a generic template. Inventory source-specific names, dates, currency amounts, percentages, counts, and other hard figures in text, tables, chart data, diagrams, and notes. Plan a clear placeholder or reusable example for each; keep numbers that define the reusable structure, such as step numbers.
- Review the conversation images and files for assets relevant to the template. Match each usable asset to a slide, save it with `save_image_asset` when needed, and use the returned asset id in the slide. Do not substitute a generic image for a relevant user asset without explaining why. If a file is not accessible, tell the user which asset is missing and ask them to provide it in a usable form.
- Read the slide-editing skill (`beautiful-ai://skills/slide-editing`) before changing slides. Finish every placeholder and release every slide mark before conversion.
- Prepare a searchable name, a concise description, useful tags, and usage instructions that identify the content teammates should replace or customize.

## Create, review, and publish

1. Call `convert_presentation_to_team_template` with the finished presentation and its metadata. Keep `preserveSource` true for an existing presentation, or set it to false for a presentation created solely as the template. The Team Presentation Template is created unpublished.
2. If the user wants a generic template, edit the returned template against the source-content inventory: replace source-specific names, figures, dates, and notes with clearly labeled placeholders and reusable instructions. Place the relevant conversation assets selected above. When preserving the source, leave it unchanged. Editing current content does not remove earlier revisions.
3. Read the finished slides again, including notes, tables, chart data, and diagrams, and check every planned replacement and asset placement against what was saved. Fix omissions, finish and release any edited slides, then show the user the completed template and metadata, and offer to publish it. Do not publish in the same turn unless the user already explicitly asked for immediate publication after creation.
4. If the user approves, call `publish_team_presentation_template` with the returned template's `presentationId`. Publishing only changes the existing template to published.
5. If the user declines or does not answer, leave the template unpublished. Do not delete it.

Each creation call makes a new attempt; repeating it may create another template. After an ambiguous error or timeout, inspect any known result before repeating creation. If no result can be confirmed, explain the uncertainty. Publication can safely be repeated.

For destination folders, organization or folder access changes, read the folders skill (`beautiful-ai://skills/folders`). Pass the chosen destination in `folderIds` during conversion, or omit it for All Team Members.
