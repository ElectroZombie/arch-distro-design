# Troubleshooting — arch-distro-design

## Artifact choice is unclear

**Symptom:** The agent proposes an ISO and `.img` at the same time.

**Cause:** The Brief category for artifact is unresolved.

**Fix:** Ask the 7 mandatory Brief questions; settle ISO vs `.img` vs payload before construction.

## Layer names are confused

**Symptom:** A desktop and build layer receive the same label.

**Cause:** `B0-B4` and `L0-L6` are separate systems.

**Fix:** Write names explicitly, for example “desktop L1” or “build B2”.

## Construction starts without a Brief

**Symptom:** A sibling skill is invoked directly and state files are missing.

**Cause:** The router entry point was skipped.

**Fix:** Stop; create `brief.md` and `artifact-contract.md`, then resume the ordered runbook.

## A change targets the wrong artifact

**Symptom:** Payload code is proposed inside the ISO or frozen repo.

**Cause:** Artifact boundaries were not enforced.

**Fix:** Move app code to its own payload repository and materialize it only from a manifest.

## Escalation

If the artifact contract remains ambiguous, do not build. Return to the Brief and record the unresolved category.
