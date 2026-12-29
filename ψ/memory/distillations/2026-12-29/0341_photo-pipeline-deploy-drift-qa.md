# Nightly Distillation — Photo Pipeline Deploy Drift & QA Guards

## Pattern 1: Verify the deployed commit before judging output quality
- A quality regression can come from running an old production commit while fixes exist only in a lab checkout.
- Guard: before evaluating or escalating output, record the actual commit and parameters on each host. If the deployed version differs from the tested candidate, treat the comparison as invalid.
- Scene/profile misclassification can silently amplify this drift, so verify detected scene and gate version together.

## Pattern 2: Two-tone clothing removal needs occlusion and false-positive checks
- Color propagation can stop early when a contrasting garment (e.g., sleeve) blocks traversal, leaving a gray/blue seam.
- Over-removal can also strip genuinely colored fabric (e.g., purple lace) into patches.
- Guard: validate on 100% crops, compare before/after/current, and add gates for partial removal and mottled output. Check both missed regions and false positives.

## Pattern 3: Treat attached focus/state files as potentially stale
- In a new chat thread, do not assume the attached state file reflects current host, role, or model.
- Guard: reconcile folder, machine, role, and model against the actual start-of-chat message; flag stale entries before acting.

## Operational note
- Comparative runs are most useful when both hosts use identical RAW input, code commit, parameters, and gate configuration; otherwise runtime or quality differences are not attributable.
