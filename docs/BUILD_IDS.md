# Build IDs for Investigation

All Cloud Build IDs from our deployment attempts. These are available for Google Support to examine internal logs.

## Latest Attempts

### Build: e5be2090-dfd5-43f0-95d5-dbb04d0fa428
- **Region:** us-east1
- **Configuration:** Full startCampaign function, CommonJS
- **Date:** 2025-11-02
- **Result:** ❌ FAILURE (step 2 exit code 1)
- **Notes:** Regional test to rule out us-central1 issue

### Build: dee392d6-a308-4e92-ba60-be20b8404fe5
- **Region:** us-central1
- **Configuration:** Minimal hello function
- **Date:** 2025-11-02
- **Result:** ❌ FAILURE (step 2 exit code 1)
- **Notes:** After granting logging.logWriter permissions

---

## Earlier Attempts

### Build: c385d196-c17f-4648-afda-79a51d73eccc
- **Region:** us-central1
- **Configuration:** CommonJS startCampaign
- **Date:** 2025-11-02
- **Result:** ❌ FAILURE (step 2 exit code 1)
- **Notes:** Fallback from ESM to test module system

### Build: 2dbe5be1-3b83-4f4c-afbf-2d175744376c
- **Region:** us-central1
- **Configuration:** ESM startCampaign
- **Date:** 2025-11-02
- **Result:** ❌ FAILURE (step 2 exit code 1)
- **Notes:** Initial Gen2 deployment attempt

### Build: 51df5c2e-fd7e-428e-ac7a-22f621821273
- **Region:** us-central1
- **Configuration:** Minimal hello function (first attempt)
- **Date:** 2025-11-02
- **Result:** ❌ FAILURE (step 2 exit code 1)
- **Notes:** Minimal isolation test

---

## Pattern Analysis

**Consistent across ALL builds:**

```
Step 0 (fetch):         ✅ SUCCESS
Step 1 (pre-buildpack): ✅ SUCCESS
Step 2 (buildpack):     ❌ FAILURE (exit code 1, no details)
```

**Builder image (consistent):**
```
us-central1-docker.pkg.dev/serverless-runtimes/google-22-full/builder/nodejs:nodejs_20251025_RC00
```

**Note:** RC00 indicates Release Candidate version

---

## How to View

Google Support can access these via:

```bash
gcloud builds describe BUILD_ID --project=pipelinepilot-prod --region=REGION
```

Or view in Cloud Console:
```
https://console.cloud.google.com/cloud-build/builds;region=REGION/BUILD_ID?project=365258353703
```
