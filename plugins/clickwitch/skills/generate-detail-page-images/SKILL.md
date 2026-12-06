---
name: generate-detail-page-images
description: Save a pack drafted in this chat to ClickWitch, render a saved section, or save an existing image to its section. Use to resume a run or assemble the requested page.
---

# Generate, Save and Assemble Detail Page Images

ClickWitch prepares the prompts and references for host image tools. Use the save flow below when the user already has an image. Generate missing images or assemble a final page only when requested. Existing saved results remain available in the original workspace.

## Select available host capabilities

Discover the installed MCP, image-generation, browser and computer-use tools. Read the applicable installed host skills before using their tools; their browser selection, attachment, download, upload and permission restrictions remain in force. This plugin does not provide a browser runtime or make a tool available merely by naming it. Do not bypass an installed browser skill with raw HTTP, shell browser automation, hidden app state or undocumented APIs.

Prefer the user's chosen rendering surface; otherwise use available supported host image tools. Treat ChatGPT picker choices such as Latest, 6 Pro, Medium effort or image-model quality as host rendering settings. They do not change ClickWitch category, concept/theme, product roles, product facts or advertising-model identity. Do not switch to a paid image API or install software to manufacture a missing capability. Ask only for the specific missing capability or user action; continue independent authorized work. Existing generation/upload authorization carries across sections, subject to host permission requirements; do not add per-section approval prompts.

## Preserve the run and inputs

- Keep the origin, `workspace_id`, and `run_id` from the result URL. Check access using `clickwitch_get_pack` or the legacy `clickwitch_get_run`. If the connection offers `clickwitch_list_packs`, use it to find an existing run in the intended workspace. Resolve the run and section before saving or creating a pack.
- `clickwitch_get_started` is a quick account/workspace summary and may show only a small slice. Use `clickwitch_list_assets` for selection work: page through `workspaces`, `products`, `brands`, `concepts`, `advertising_models` and `categories` with the real `workspace_id`, `query`, `limit` and `cursor` values. Apply `category_top` to category/concept selection and `modelMode` to concept/model eligibility. An omitted item is not absent. Keep paging or inspect the existing workspace UI before creating replacements.
- Chat attachments are not yet ClickWitch assets. Save local product/brand files through the correct workspace's existing web editor when needed. Do not require public hosting of private files or pass local paths/base64 to URL-only MCP inputs.
- Preserve product evidence, package/logo appearance, factual claims, language, selected advertising-model identity and its role/crop restrictions. Reference layouts are visual guidance, not evidence for claims or permission to replace the selected model. Do not add invented endorsements, metrics or product features.
- ClickWitch uses one page from the account's current creation allowance when it completes a new pack. Show the quoted remaining allowance and ask for approval. The image credit balance stays the same. On a legacy connection, set `use_production_credit: true` only after approval. Resume with the existing pack. `clickwitch_prepare_section_image` is read-only.

## Save a pack drafted in this conversation

When a customer asks to save their draft, preserve their section titles, copy, image prompts and section order. Resolve the selected ClickWitch workspace and product. With a write connection, call `clickwitch_import_pack_draft` and keep the same request ID and arguments if the response is lost. Return the saved pack's review link. Importing consumes zero monthly pack starts and zero image credits. Never substitute `clickwitch_create_pack` for an import; that operation starts server generation and uses a pack allowance.

For a read-only connection, use `clickwitch_open_pack_draft_import` to get the browser import link and provide the draft for pasting. If the account needs Pro, share the subscription link returned by ClickWitch.

When the customer asks **ClickWitch** to draw a saved section, quote it with `clickwitch_create_image_job` and `confirm: false`. If credits are insufficient, share the returned top-up link. Otherwise show the price of one image credit and ask for approval before confirming the same request. Poll the accepted job with `clickwitch_get_job`. If the customer supplies an existing image instead, use the free save flow below.

## Choose filtered inputs before creating a pack

When the user asks to rebuild, compare or create packs from existing choices, reuse those existing assets first. Do not recreate the same brand, product, concept or model just because it is not in the first summary page.

1. Resolve the intended workspace with `clickwitch_list_assets(kind: "workspaces")`, using `query` when the user named a brand, campaign or saved workspace. Use the exact `workspace_id` from the selected workspace for all following lists.
2. List products and brands in that workspace. Select only ready products and ready brands unless the user explicitly asked to repair missing assets first. For multi-product sets, preserve every selected product id and pass a matching `product_roles` entry for each id; keep the single main product first.
3. List `categories` and choose the nearest ready `category_top` for the product domain. Then list `concepts` with that `category_top` and the desired `modelMode`. Treat the chosen concept as the ClickWitch theme. Do not invent theme or category ids.
4. If the pack requires a human model, list `advertising_models` with the chosen `workspace_id`, a practical `query` when needed, and `modelMode: "require_model"`. Select only `readiness.state: "ready"` candidates unless the task is specifically to repair or build a model asset. If the pack is product-only, pass `modelMode: "product_only"` and do not pick an advertising model.
5. Use the public section guide if the customer wants help choosing a layout. Send the chosen section family with the pack request. ClickWitch selects the reference for each section on the server.
6. For language matrices such as Korean, Japanese and English, create one run per requested `language` while holding workspace, products, brand, category, concept/theme, model mode, advertising-model choice and product roles fixed unless the user asks for different local adaptation.
7. For baseline or A/B comparisons, keep a manifest that labels each run/output by input set, language and host rendering surface. Do not widen the comparison matrix beyond the user's requested variants.

## Read readiness and saved state

1. Call `clickwitch_get_started` in the intended workspace. For a new pack, refine the selected assets with `clickwitch_list_assets` before calling `clickwitch_create_pack`. For a known run, call `clickwitch_get_pack` or the legacy `clickwitch_get_run` with `response_format: "concise"`. Only create a pack when the user requests one and the connected tool's requirements are met.
2. Wait for actual `ready` status with bounded retries appropriate to the host/runtime. If status stays pending but other independent work remains, continue that work before reporting. If there is no useful independent work left, report the current state and resumable URL. Read the ready run with `response_format: "detailed"` for exact section IDs and order. If truncated, request its omitted section IDs with `section_ids`; never infer IDs from titles/templates.
3. Open the exact MCP result-page link on the connected origin, normally `/dashboard/workspace/results/<run_id>?workspaceId=<workspace_id>`. In **섹션별 생성**, inspect saved thumbnails/versions and custom-image sections. Record which generated sections are already saved and skip them unless the user asked to regenerate. MCP readiness alone is not evidence of saved images. If web inspection is unavailable, use verified saved-state information or ask for it before regenerating an uncertain section.
4. Maintain a section-to-file record: `run_id`, `workspace_id`, `section_id`, order/title, actual output file/link, and state (`not_started`, `generated`, `saved`, `failed`). Add final merge link/status separately. Save `clickwitch-handoff.json` when supported; otherwise retain a compact mapping in the response. Never invent local paths or download links.

## Continue an existing pack

The browser extension queue is retired. Inspect the original result page and preserve saved sections. Render only missing sections through supported host tools, then save and verify each result in its original section. Continue the existing pack with its original run ID.

Discover the connected server's pack generation and status tools. Preserve the user's selected inputs, and poll the returned run until ready. ClickWitch writes the section prompts. If the connection lacks pack generation or cannot represent a selected input, direct the user to the ClickWitch editor and identify the missing capability.

## Render one missing section with a user-selected host surface

Skip custom-image sections; they are existing user content. Use the connected server's actual tool inventory to select a complete execution kit:

- **Prepared kit:** when `clickwitch_prepare_section_image` is available, call it with the real run/section IDs. Use **structuredContent.prompt** when available; otherwise extract only the fenced **실행 프롬프트** from the first text block, not its metadata, host instructions or footer. Pair that exact prompt with **all ordered MCP image blocks immediately after the text block**, only for this section. For HOOK/HERO sections, inspect the returned reference roles before rendering. If product/model references are present but the visual layout/template reference is absent, record that the section is text-only for template guidance and do not claim full HERO-template fidelity unless a supported layout reference is restored or the user accepts the limitation.
- **Detailed kit:** when preparation is unavailable, use `clickwitch_get_pack` or the legacy `clickwitch_get_run` with `response_format: "detailed"` and the exact section ID. Use the returned execution prompt and ordered attachment manifest. Resolve every listed attachment to its actual file through supported host tools or the matching web reference control. Match the returned filename, role, and section. Continue when the prompt and complete manifest are available.

If a section returns `host_image_ready: false` or `protected_template_reference`, show its review link. For ClickWitch rendering, request the same section’s image quote and show the cost before starting it.

For either format, request omitted section IDs when text is truncated, remove surrounding Markdown fences only if the host requires plain text, and inspect attachment roles/order. Product and selected-model references must not be dropped or replaced, even if a legacy manifest labels them optional. Do not attach a preceding generated section unless MCP explicitly returns it. If a required file is unresolved or preparation refuses, continue independent read-only/saved-state work and record `blocked_incomplete_reference_kit` with the exact missing filename/role and resumable run/section. Do not render a partial kit, invent URLs, or claim that plugin installation upgraded the server.

- **Native image tools:** follow the installed image skill's reference mechanism. Transfer the complete returned set as supported image references or real local files without changing order. If the host cannot address every returned image, resolve that limitation before rendering; do not substitute thumbnails or guess paths.
- **ChatGPT through browser/computer use:** open a fresh conversation per section (or a genuinely empty composer with no inherited references). Obtain the returned image blocks as actual files using supported host attachment/file facilities. Upload in the returned order, waiting for each attachment to settle; verify the attachment count/sequence before submission. Insert the unchanged prompt and send once. Wait for a completed image, distinguish it from progress/errors/limits, and download the actual generated output with supported browser/computer controls. Never scrape credentials or use private ChatGPT APIs. If downloads or attachment transfer are unavailable, stop this section at its precise pending step and supply the exact kit.

Keep the output associated with its section, e.g. `01-HOOK-<section_id>.png` with a filesystem-safe name. A visible image is only `generated`. If generation is uncertain after a timeout, inspect the existing conversation/result before retrying to avoid duplicate renders. Continue to saving before starting another section. Retry a transient failed save using the already-generated file, not another image generation.

## Save an image to its ClickWitch section

Use the exact `run_id` and `section_id` from the ready pack. Save only when the user asks. Saving an existing image uses zero ClickWitch credits.

1. If `clickwitch_save_section_image` is available, pass one host-supplied `file` with its download URL or an `image_url` that directly downloads the image over HTTPS. Use the host's actual file reference. The tool accepts static PNG, JPEG, and WebP images up to 10 MiB. Retry a failed handoff with the same image. If its link expires, select the image again or obtain a fresh download link.
2. If the connection is read-only and offers `clickwitch_prepare_section_image_save`, pass the same source when available. Open the returned `save_url` and confirm the save as the signed-in owner. Call without a source to show the ChatGPT file picker when available, or to get the section's `review_url`. A save link is ready for confirmation. Mark the image saved after confirmation succeeds.
3. If the host cannot supply a downloadable image or neither tool is available, open the original section in ClickWitch and use its image upload control. Match the exact section ID and title. Wait for completion and check the saved thumbnail or version.
4. Share `review_url` after a successful MCP save. For a full page, verify the intended versions in the editor before assembly. Reuse generated files for pending saves after an interruption.

## Assemble and verify the final page

When all required sections have images, review selected versions and existing section order in **섹션별 생성**. Preserve the user's order unless an edit was requested. Open **최종 정리**, choose **세로 병합 이미지 만들기**, wait for completion, then use **최종 이미지 열기** or **최종 이미지 다운로드**. Verify the actual final image opens and contains the intended sections in order, including custom sections. If an existing final already matches current selections/order, reuse it; a final made before subsequent edits is stale and must be rebuilt.

Only report the detail page complete after saved sections and the current merged final are verified. Report generated, failed and pending-save/merge sections separately when blocked, with the exact result URL and available files. Continue all supported authorized UI work before handing off; a generic instruction for the user to upload is a fallback only when the necessary host capability or access is unavailable.

## Boundaries

- Korean shopper copy uses `ko`, US `en`, Japan `jp` (not `ja`). Keep the pack's language and exact prompt.
- Free-plan coaching responses are not operational pack data. Missing/foreign runs remain missing; do not reveal existence hints or bypass entitlements.
- Image generation limits belong to the chosen host/service; do not promise shared provider allowances or free rendering.
- Do not start ClickWitch subscription checkout, expose tokens or publish private references. Respect tool-provided account/credit errors and the user's scope.
