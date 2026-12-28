# Nebula Studio AI · Android v0.1.6

A native Android workspace for local projects and a single coding model, DeepSeek V4.1 Flash via Inferaft. No credentials are embedded in the APK.

## Build
GitHub Actions → **Android APK** → Run workflow (or push to main). Download `NebulaStudioAI-APK` from the successful run's artifacts and extract app-debug.apk. Gradle dependencies and task outputs are cached using setup-gradle and Gradle's build cache. A cached debug key is used for testing updates; it is not a permanent production signing solution. If GitHub evicts it, the debug APK may require reinstall. Export backups before uninstalling.

## Setup
1. Install the APK, create/select a project.
2. Enter an Inferaft API key from an **unfunded free-only account** in Settings. Confirm the free account checkbox. The app allows only `deepseek-v4.1-flash` at `https://inferaft.com/v1/chat/completions`. It stops on API errors, estimated daily/rolling five-hour quotas, and after the published free promotion ends (2027-01-09 UTC). Provider quota can differ from the locally measured usage, especially if other clients use the same key.
3. For GitHub, create a fine-grained personal access token limited to your selected repositories, Contents read/write and Actions read/write. Add Workflows write only if you intend to change workflow files. The app does not expose keys to the AI. Code read by the agent and file excerpts for AI backup descriptions are sent to Inferaft; only use it for code you are authorized to share.
4. GitHub tab: enter owner/repository and branch, then download the snapshot. Push creates **a new branch** after explicit user approval; it does not force push or merge. Workflow dispatch also requires approval and requires a workflow that supports workflow_dispatch.
5. The backup tab stores locally inside the app, with date, manifest, AI description (when API available) and SHA-256. Export via the Android file picker to Documents/Downloads for copies that survive app removal. Import, verify, restore locally or push to a new GitHub branch after confirmation.

## Rate limits
For HTTP 429, the app respects Retry-After, applies exponential backoff and jitter, and retries up to three times while keeping the current task context. Capacity errors (including free_daily_busy) are distinct from exhausted allowance. After retry exhaustion, long Retry-After, or explicit quota exhaustion, the task pauses with its in-memory context. Resume honors the stored cooldown; actual quota exhaustion requires checking the console. HTTP 402 stops; provider limits cannot be bypassed. Chat mode now sends no tool schema; choose Agent to edit files.

## Connection recovery
DNS, refused connection and no route failures retry the same model request up to five times (2/4/8/16/30 seconds), using Android’s active network on retries. After exhaustion, resume the same in-memory agent session without replaying finished tools. New tasks, project changes and file edits invalidate the paused session. Restarting the process loses the session; already saved files remain. No automatic replay for ambiguous read timeouts.

## Interaction
Studio controls do not flash or scale on touch. Keyboard focus remains visible. Generated pages retain their own styling.

## Live preview
Open Preview during an active agent task, even before an HTML file exists. It automatically finds a local HTML entry and refreshes about 850 ms after the last file change. Auto can be paused for interaction; reload and HTML selection are available. Generated pages run in a separate WebView without the Studio bridge, local file access, or network access. Local JS/CSS/assets must be vendored. Refresh restarts the page state, not hot-module replacement. The 3D animated activity indicator shows actual operation events and completed file changes, not private model reasoning or invented percentages.

## Current MVP scope
- Chat / Plan / Agent, actual tool-call loop (list/read/create/replace/delete with confirmation), per-operation activity and expandable line change display. Recent user/assistant conversation persists per project; detailed tool event timeline is session-local.
- Local project selection and text editor, local HTML preview in separate WebView with no bridge.
- GitHub snapshots via REST, branch commit, workflow listing/dispatch and runs status; the agent can inspect runs/jobs and propose a new branch or dispatch (confirmation required).
- Offline backups and ZIP import/export.
- Token counters are local and conservative, not the provider's account balance.
- Native Android Keystore encrypts credentials.
- No arbitrary terminal, Android build execution on device, Blender, 3D asset generation service, PR/merge automation, full Git history, or binary model editor yet. A web game can be authored with local HTML/CSS/JS/WebGL; dependencies and assets must be vendored. Preview is not a full sandbox for arbitrary native code.
- Project limits: 80 MB, 8 MB per file, 3000 files, no symlinks/submodules. Editor and AI read limits are lower. Excludes common secret paths, not a complete secret scanner. Push preserves excluded remote paths. This is a snapshot workflow, not a full Git clone.

## License
Project source for the account owner. Third-party Android/Gradle tools retain their licenses.
