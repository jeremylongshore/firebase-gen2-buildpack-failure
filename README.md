# Firebase Functions Gen2 → Cloud Build Failure (Help Wanted)

**Status:** 🔴 Blocked - All deployments fail at Cloud Build buildpack step  
**Project:** pipelinepilot-prod (365258353703)  
**Region:** us-central1 (also tested us-east1 - same failure)

## TL;DR

Firebase Functions Gen2 deployments **consistently fail** at Cloud Build step 2 (`/cnb/lifecycle/creator`) with **exit code 1** and **no error logs**, even for a 3-line "hello world" function. Tried ESM, CommonJS, multiple regions, granted all IAM permissions - identical failure every time.

**This appears to be a systemic Cloud Build/buildpack issue, not application code.**

## What We Need Help With

- Understanding why the buildpack exits with code 1 with no logs
- Identifying if this is a known builder regression
- Guidance on what else to check (org policies, quotas, permissions)
- Any similar cases you've seen and how they were resolved

## Quick Links

- 📋 [Full Investigation Report (AAR)](docs/AAR.md) - Complete timeline and evidence
- 🎫 [GCP Support Template](docs/SUPPORT_TEMPLATE.txt) - Ready to submit
- 🔢 [Build IDs](docs/BUILD_IDS.md) - All failed build attempts

## The Problem

**Every deployment fails identically:**

```
Build step failure: build step 2 "us-central1-docker.pkg.dev/serverless-runtimes/
google-22-full/builder/nodejs:nodejs_20251025_RC00" failed: 
step exited with non-zero status: 1
```

**Pattern:**
- ✅ Step 0 (fetch from GCS): SUCCESS
- ✅ Step 1 (pre-buildpack): SUCCESS  
- ❌ Step 2 (buildpack): FAILURE (exit code 1, no details)

## What We've Tried

| Approach | Result |
|----------|--------|
| ESM configuration | ❌ Failed |
| CommonJS configuration | ❌ Failed (identical) |
| Minimal 3-line function | ❌ Failed (identical) |
| Different region (us-east1) | ❌ Failed (identical) |
| Granted logging.logWriter | ✅ Granted, but logs still empty |
| Checked org policies | ✅ None blocking |
| Verified quotas | ✅ No issues |
| All required APIs enabled | ✅ All enabled |

## Evidence This Is NOT Code

**Minimal function that fails:**
```typescript
import { onRequest } from "firebase-functions/v2/https";

export const hello = onRequest((_, res) => {
  res.json({ ok: true, ts: Date.now() });
});
```

This 3-line function fails **identically** to the complex function. Code compiles successfully locally. TypeScript is correct. Imports are correct.

## Project Details

- **Project ID:** pipelinepilot-prod
- **Project Number:** 365258353703
- **Organization ID:** 962837652878
- **Created:** 2025-10-31 (very recent)
- **Regions Tested:** us-central1, us-east1
- **Node Runtime:** 20
- **Builder Image:** `nodejs_20251025_RC00` (Release Candidate - potentially unstable?)

## Build IDs for Investigation

All builds available for GCP Support to examine:

1. `e5be2090-dfd5-43f0-95d5-dbb04d0fa428` (us-east1, latest)
2. `dee392d6-a308-4e92-ba60-be20b8404fe5` (us-central1, minimal hello)
3. `c385d196-c17f-4648-afda-79a51d73eccc` (us-central1, CommonJS)
4. `2dbe5be1-3b83-4f4c-afbf-2d175744376c` (us-central1, ESM)
5. `51df5c2e-fd7e-428e-ac7a-22f621821273` (us-central1, minimal hello v1)

## How You Can Help

**If you've seen this before:**
- Comment with similar cases and solutions
- Share known builder regressions or bugs
- Suggest specific IAM/org policy checks

**If you work at Google:**
- Can you access internal logs for these Build IDs?
- Is there a known issue with `nodejs_20251025_RC00`?
- Any project-level flags that might cause this?

**Community help:**
- Review our [investigation report](docs/AAR.md)
- Suggest things we haven't tried
- Share this with people who might know

## Contact

**Developer:** Jeremy Longshore  
**Email:** [Redacted - see Issues tab]

Feel free to open an Issue or comment on existing ones. We're actively monitoring this repo.

---

**License:** MIT  
**Created:** 2025-11-02
