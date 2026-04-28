# eSUSTAV Measurement Guide

A step-by-step guide to replicate the baseline and MFE performance measurements for the thesis hypothesis validation.

---

## Table of Contents

1. [Prerequisites](#1-prerequisites)
2. [Environment Setup](#2-environment-setup)
3. [Monolith Baseline Measurements](#3-monolith-baseline-measurements)
   - [3.1 Build Time](#31-build-time)
   - [3.2 Bundle Size](#32-bundle-size)
   - [3.3 Lighthouse Performance](#33-lighthouse-performance)
   - [3.4 Memory (Heap Snapshot)](#34-memory-heap-snapshot)
4. [MFE Post-Migration Measurements](#4-mfe-post-migration-measurements)
   - [4.1 Build Time (Cold Cache)](#41-build-time-cold-cache)
   - [4.2 Build Time (Warm Cache)](#42-build-time-warm-cache)
   - [4.3 Build Time (Sequential)](#43-build-time-sequential)
   - [4.4 Build Time (Affected)](#44-build-time-affected)
   - [4.5 Bundle Size Per Module](#45-bundle-size-per-module)
   - [4.6 Lighthouse Performance](#46-lighthouse-performance)
   - [4.7 Memory (Heap Snapshot)](#47-memory-heap-snapshot)
   - [4.8 Deployment Independence (H4)](#48-deployment-independence-h4)
5. [Results Template](#5-results-template)
6. [Hypothesis Calculations](#6-hypothesis-calculations)

---

## 1. Prerequisites

### Required Software

```bash
# Check Node.js (requires 18+)
node --version

# Check npm (requires 9+)
npm --version

# Check Chrome
/Applications/Google\ Chrome.app/Contents/MacOS/Google\ Chrome --version  # macOS
google-chrome --version  # Linux

# Install Lighthouse CLI globally
npm install -g lighthouse

# Verify Lighthouse
lighthouse --version
```

### Required Repositories

```bash
# Clone both repositories
git clone <monolith-repo-url> dev-esustav-public
git clone <mfe-repo-url> dev-esustav-mfe
```

---

## 2. Environment Setup

### Record Your Environment

Run these commands and fill in the table below:

```bash
# System info (macOS)
sysctl -n machdep.cpu.brand_string
sysctl -n hw.memsize | awk '{print $1/1024/1024/1024 " GB"}'
sw_vers

# System info (Linux)
cat /proc/cpuinfo | grep "model name" | head -1
free -h | grep Mem
cat /etc/os-release | head -2

# Software versions
node --version
npm --version
lighthouse --version
```

### Environment Table

| Attribute | Value |
|-----------|-------|
| Machine | |
| CPU | |
| RAM | |
| OS | |
| Node.js | |
| npm | |
| Chrome | |
| Lighthouse CLI | |
| Date collected | |

---

## 3. Monolith Baseline Measurements

### 3.1 Build Time

**Purpose:** Measure full production build time for the monolithic Vite application.

#### Step 1: Install dependencies

```bash
cd dev-esustav-public/frontend
npm install
```

#### Step 2: Create .env file (if not exists)

```bash
echo "VITE_GOOGLE_CLIENT_ID=test-client-id" > .env
```

#### Step 3: Run build 3 times (clear dist between runs)

```bash
# Run 1
rm -rf dist/ && time npm run build 2>&1 | tee ../../measurements/build_monolith_1.log

# Run 2
rm -rf dist/ && time npm run build 2>&1 | tee ../../measurements/build_monolith_2.log

# Run 3
rm -rf dist/ && time npm run build 2>&1 | tee ../../measurements/build_monolith_3.log
```

#### Results Table

| Run | Real time (s) |
|-----|---------------|
| 1   |               |
| 2   |               |
| 3   |               |
| **Median** | |

> **Note:** Use the `real` time from the output. Calculate median by sorting the 3 values and taking the middle one.

---

### 3.2 Bundle Size

**Purpose:** Measure total bundle size and identify largest chunks.

#### Commands

```bash
cd dev-esustav-public/frontend

# Total dist size
du -sh dist/

# Assets size
du -sh dist/assets/

# Top 10 largest JS chunks
find dist/ -name "*.js" -exec du -k {} \; | sort -rn | head -10

# Top 5 largest CSS files
find dist/ -name "*.css" -exec du -k {} \; | sort -rn | head -5
```

#### Results Table

| Metric | Value |
|--------|-------|
| Total dist/ | |
| Main entry chunk | |

**Top 5 Chunks by Size:**

| Chunk | Size (KB) |
|-------|-----------|
| 1. | |
| 2. | |
| 3. | |
| 4. | |
| 5. | |

---

### 3.3 Lighthouse Performance

**Purpose:** Measure TTI, FCP, LCP and performance score.

#### Step 1: Start preview server

```bash
cd dev-esustav-public/frontend
npm run serve &
sleep 3

# Verify server is running
curl -s -o /dev/null -w "%{http_code}" http://localhost:4173
# Should return 200
```

#### Step 2: Run Lighthouse 3 times

```bash
# Run 1
lighthouse http://localhost:4173 \
  --output=json \
  --output-path=../../measurements/lighthouse_monolith_run1.json \
  --chrome-flags="--headless --no-sandbox" \
  --throttling.cpuSlowdownMultiplier=4 \
  --only-categories=performance

# Run 2
sleep 2
lighthouse http://localhost:4173 \
  --output=json \
  --output-path=../../measurements/lighthouse_monolith_run2.json \
  --chrome-flags="--headless --no-sandbox" \
  --throttling.cpuSlowdownMultiplier=4 \
  --only-categories=performance

# Run 3
sleep 2
lighthouse http://localhost:4173 \
  --output=json \
  --output-path=../../measurements/lighthouse_monolith_run3.json \
  --chrome-flags="--headless --no-sandbox" \
  --throttling.cpuSlowdownMultiplier=4 \
  --only-categories=performance
```

#### Step 3: Extract metrics from JSON

```bash
for i in 1 2 3; do
  echo "=== Run $i ==="
  cat ../../measurements/lighthouse_monolith_run${i}.json | python3 -c "
import json, sys
data = json.load(sys.stdin)
audits = data['audits']
score = data['categories']['performance']['score'] * 100
tti = audits.get('interactive', {}).get('numericValue', 'N/A')
fcp = audits.get('first-contentful-paint', {}).get('numericValue', 'N/A')
lcp = audits.get('largest-contentful-paint', {}).get('numericValue', 'N/A')
print(f'Score: {score:.0f}')
print(f'TTI: {tti:.0f} ms' if isinstance(tti, float) else f'TTI: {tti}')
print(f'FCP: {fcp:.0f} ms' if isinstance(fcp, float) else f'FCP: {fcp}')
print(f'LCP: {lcp:.0f} ms' if isinstance(lcp, float) else f'LCP: {lcp}')
"
done
```

#### Step 4: Stop preview server

```bash
pkill -f "vite preview"
```

#### Results Table

| Run | TTI (ms) | FCP (ms) | LCP (ms) | Score |
|-----|----------|----------|----------|-------|
| 1   |          |          |          |       |
| 2   |          |          |          |       |
| 3   |          |          |          |       |
| **Median** | | | | |

---

### 3.4 Memory (Heap Snapshot)

**Purpose:** Measure runtime memory consumption using Chrome DevTools.

> ⚠️ **This is a manual measurement** — requires Chrome DevTools interaction.

#### Prerequisites
- Backend must be running on port 8000
- Preview server must be running

#### Steps

1. **Start the preview server:**
   ```bash
   cd dev-esustav-public/frontend
   npm run serve
   ```

2. **Open Chrome** (Incognito mode, no extensions):
   ```
   http://localhost:4173
   ```

3. **Login** to the application and wait for home page to fully render

4. **Take heap snapshot (after login):**
   - Open DevTools (`Cmd+Option+I` or `F12`)
   - Go to **Memory** tab
   - Select **Heap snapshot**
   - Click **Take snapshot**
   - Record **Total size** from the snapshot

5. **Navigate to one module** (e.g., `/activity`)
   - Wait for full load (no spinners)
   
6. **Take heap snapshot (one module active):**
   - Click **Take snapshot** again
   - Record **Total size**

7. **Repeat 3 times** (reload page between each measurement)

#### Results Table

| Run | After login (MB) | One module active (MB) |
|-----|-----------------|----------------------|
| 1   |                 |                      |
| 2   |                 |                      |
| 3   |                 |                      |
| **Median** | | |

---

## 4. MFE Post-Migration Measurements

### 4.1 Build Time (Cold Cache)

**Purpose:** Measure full build time with no Nx cache.

#### Step 1: Install dependencies

```bash
cd dev-esustav-mfe
npm install
```

#### Step 2: Run cold builds 3 times

```bash
# Run 1 (clear all caches first)
rm -rf .nx/cache dist/ node_modules/.cache
NX_DAEMON=false time npx nx run-many --target=build --all --parallel --maxParallel=7 --skip-nx-cache 2>&1 | tee ../measurements/build_mfe_cold_1.log

# Run 2
rm -rf .nx/cache dist/ node_modules/.cache
NX_DAEMON=false time npx nx run-many --target=build --all --parallel --maxParallel=7 --skip-nx-cache 2>&1 | tee ../measurements/build_mfe_cold_2.log

# Run 3
rm -rf .nx/cache dist/ node_modules/.cache
NX_DAEMON=false time npx nx run-many --target=build --all --parallel --maxParallel=7 --skip-nx-cache 2>&1 | tee ../measurements/build_mfe_cold_3.log
```

#### Results Table

| Run | Real time (s) |
|-----|---------------|
| 1   |               |
| 2   |               |
| 3   |               |
| **Median** | |

---

### 4.2 Build Time (Warm Cache)

**Purpose:** Measure build time when all outputs are cached (H6).

#### Commands

```bash
cd dev-esustav-mfe

# First, ensure cache is populated (run a build without --skip-nx-cache)
NX_DAEMON=false npx nx run-many --target=build --all --parallel --maxParallel=7

# Run 1 (should hit cache)
NX_DAEMON=false time npx nx run-many --target=build --all --parallel --maxParallel=7

# Run 2
NX_DAEMON=false time npx nx run-many --target=build --all --parallel --maxParallel=7

# Run 3
NX_DAEMON=false time npx nx run-many --target=build --all --parallel --maxParallel=7
```

> **Expected output:** `Nx read the output from the cache instead of running the command for 8 out of 8 tasks.`

#### Results Table

| Run | Real time (s) | Cache hits |
|-----|---------------|------------|
| 1   |               | 8/8        |
| 2   |               | 8/8        |
| 3   |               | 8/8        |
| **Median** | | |

---

### 4.3 Build Time (Sequential)

**Purpose:** Measure build time without parallelization (baseline for H2).

#### Commands

```bash
cd dev-esustav-mfe

# Run 1
npx nx reset --onlyCache; rm -rf dist/
NX_DAEMON=false time npx nx run-many --target=build --all --parallel --maxParallel=1 --skip-nx-cache

# Run 2
npx nx reset --onlyCache; rm -rf dist/
NX_DAEMON=false time npx nx run-many --target=build --all --parallel --maxParallel=1 --skip-nx-cache

# Run 3
npx nx reset --onlyCache; rm -rf dist/
NX_DAEMON=false time npx nx run-many --target=build --all --parallel --maxParallel=1 --skip-nx-cache
```

#### Results Table

| Run | Real time (s) |
|-----|---------------|
| 1   |               |
| 2   |               |
| 3   |               |
| **Median** | |

---

### 4.4 Build Time (Affected)

**Purpose:** Measure build time when only one module is changed (H1).

#### Step 1: Ensure cache is populated

```bash
cd dev-esustav-mfe
rm -rf .nx/cache dist/
NX_DAEMON=false npx nx run-many --target=build --all --parallel --maxParallel=7 --skip-nx-cache
```

#### Step 2: Make a change to one module

```bash
# Add a comment to einfo App.tsx
sed -i '' '1i\
// Test change for measurement
' apps/einfo/src/App.tsx

# Verify change
head -2 apps/einfo/src/App.tsx
```

#### Step 3: Check affected projects

```bash
NX_DAEMON=false npx nx show projects --affected --base=HEAD~0
# Should show only: einfo
```

#### Step 4: Run affected build 3 times

```bash
# Run 1
NX_DAEMON=false time npx nx affected --target=build --base=HEAD~0 --skip-nx-cache

# Run 2
NX_DAEMON=false time npx nx affected --target=build --base=HEAD~0 --skip-nx-cache

# Run 3
NX_DAEMON=false time npx nx affected --target=build --base=HEAD~0 --skip-nx-cache
```

#### Step 5: Revert the change

```bash
git checkout apps/einfo/src/App.tsx
```

#### Results Table

| Run | Real time (s) | Projects built |
|-----|---------------|----------------|
| 1   |               | einfo + shared |
| 2   |               | einfo + shared |
| 3   |               | einfo + shared |
| **Median** | | |

---

### 4.5 Bundle Size Per Module

**Purpose:** Measure individual module sizes and total MFE bundle.

#### Commands

```bash
cd dev-esustav-mfe

# Ensure all modules are built
NX_DAEMON=false npx nx run-many --target=build --all --parallel --maxParallel=7

# Get sizes for each module
echo "=== Bundle sizes per module ==="
for app in shell einfo eaktivnosti epartneri eizbori eadmin suprach; do
  if [ -d "apps/$app/dist" ]; then
    total=$(du -sk apps/$app/dist/ | cut -f1)
    remote=$(du -k apps/$app/dist/remoteEntry.js 2>/dev/null | cut -f1 || echo "N/A")
    echo "$app: total=${total}KB, remoteEntry=${remote}KB"
  fi
done

# Shared package size
echo ""
echo "Shared package:"
du -sk packages/shared/dist/

# Shell main chunks
echo ""
echo "Shell largest chunks:"
find apps/shell/dist -name "*.js" -exec du -k {} \; | sort -rn | head -5
```

#### Results Table

| Module | remoteEntry.js (KB) | Total dist (KB) |
|--------|--------------------:|----------------:|
| shell  |                     |                 |
| einfo  |                     |                 |
| eaktivnosti |               |                 |
| epartneri |                 |                 |
| eizbori |                   |                 |
| eadmin |                    |                 |
| suprach |                   |                 |
| shared |                    |                 |
| **Total** |                 |                 |

---

### 4.6 Lighthouse Performance

**Purpose:** Measure MFE runtime performance.

#### Step 1: Start all MFE servers

```bash
cd dev-esustav-mfe

# Kill any existing processes on MFE ports
lsof -ti :3001,:3002,:3003,:3004,:3005,:3006,:5173 2>/dev/null | xargs kill -9 2>/dev/null

# Start all servers
npm run serve:all &

# Wait for servers to start
sleep 15

# Verify servers are running
curl -s -o /dev/null -w "Shell (5173): %{http_code}\n" http://localhost:5173
curl -s -o /dev/null -w "einfo (3001): %{http_code}\n" http://localhost:3001
```

#### Step 2: Run Lighthouse 3 times

```bash
# Run 1
lighthouse http://localhost:5173 \
  --output=json \
  --output-path=../measurements/lighthouse_mfe_run1.json \
  --chrome-flags="--headless --no-sandbox" \
  --throttling.cpuSlowdownMultiplier=4 \
  --only-categories=performance

# Run 2
sleep 2
lighthouse http://localhost:5173 \
  --output=json \
  --output-path=../measurements/lighthouse_mfe_run2.json \
  --chrome-flags="--headless --no-sandbox" \
  --throttling.cpuSlowdownMultiplier=4 \
  --only-categories=performance

# Run 3
sleep 2
lighthouse http://localhost:5173 \
  --output=json \
  --output-path=../measurements/lighthouse_mfe_run3.json \
  --chrome-flags="--headless --no-sandbox" \
  --throttling.cpuSlowdownMultiplier=4 \
  --only-categories=performance
```

#### Step 3: Extract metrics

```bash
for i in 1 2 3; do
  echo "=== MFE Run $i ==="
  cat ../measurements/lighthouse_mfe_run${i}.json | python3 -c "
import json, sys
data = json.load(sys.stdin)
audits = data['audits']
score = data['categories']['performance']['score'] * 100
tti = audits.get('interactive', {}).get('numericValue', 'N/A')
fcp = audits.get('first-contentful-paint', {}).get('numericValue', 'N/A')
lcp = audits.get('largest-contentful-paint', {}).get('numericValue', 'N/A')
print(f'Score: {score:.0f}')
print(f'TTI: {tti:.0f} ms' if isinstance(tti, float) else f'TTI: {tti}')
print(f'FCP: {fcp:.0f} ms' if isinstance(fcp, float) else f'FCP: {fcp}')
print(f'LCP: {lcp:.0f} ms' if isinstance(lcp, float) else f'LCP: {lcp}')
"
done
```

#### Step 4: Stop servers

```bash
pkill -f "nx serve"
pkill -f "webpack"
```

#### Results Table

| Run | TTI (ms) | FCP (ms) | LCP (ms) | Score |
|-----|----------|----------|----------|-------|
| 1   |          |          |          |       |
| 2   |          |          |          |       |
| 3   |          |          |          |       |
| **Median** | | | | |

---

### 4.7 Memory (Heap Snapshot)

**Purpose:** Measure MFE runtime memory consumption.

> ⚠️ **This is a manual measurement** — requires Chrome DevTools interaction.

#### Prerequisites
- Backend must be running on port 8000
- All MFE servers must be running (`npm run serve:all`)

#### Steps

1. **Start the MFE servers:**
   ```bash
   cd dev-esustav-mfe
   npm run serve:all
   ```

2. **Open Chrome** (Incognito mode, no extensions):
   ```
   http://localhost:5173
   ```

3. **Login** and wait for shell to fully render (only shell loaded at this point)

4. **Take heap snapshot (after login - shell only):**
   - Open DevTools → Memory → Heap snapshot
   - Record **Total size**

5. **Navigate to one module** (e.g., click on eAktivnosti → `/activity`)
   - Wait for module to fully load
   
6. **Take heap snapshot (shell + one module):**
   - Record **Total size**

7. **Repeat 3 times** (reload page between each)

#### Results Table

| Run | After login (MB) | One module active (MB) |
|-----|-----------------|----------------------|
| 1   |                 |                      |
| 2   |                 |                      |
| 3   |                 |                      |
| **Median** | | |

---

### 4.8 Deployment Independence (H4)

**Purpose:** Verify that modules can be deployed independently.

#### Test Procedure

```bash
cd dev-esustav-mfe

# Step 1: Start docker-compose stack
docker-compose up -d

# Step 2: Verify all modules are accessible
curl -s -o /dev/null -w "%{http_code}" http://localhost:8700
# Should return 200

# Step 3: Make a visible change in einfo
echo "// Deployment test change $(date)" >> apps/einfo/src/App.tsx

# Step 4: Check affected projects
NX_DAEMON=false npx nx show projects --affected --base=HEAD~0
# Should show only: einfo

# Step 5: Rebuild only einfo
NX_DAEMON=false npx nx build einfo

# Step 6: Rebuild and restart only einfo container
docker-compose build esustav_einfo
docker-compose up -d esustav_einfo

# Step 7: Verify change is visible
# Open http://localhost:8700/info and check for the change

# Step 8: Verify other modules still work
# Navigate to /activity, /partners, etc. — should work without restart

# Step 9: Revert change
git checkout apps/einfo/src/App.tsx
```

#### Results Table

| Check | Result |
|-------|--------|
| Affected projects reported by nx | |
| Containers redeployed | |
| Other modules unaffected | yes / no |
| **Result** | PASS / FAIL |

---

## 5. Results Template

Copy this template to record your final results:

```markdown
# Measurement Results — [Your Name/Date]

## Environment
| Attribute | Value |
|-----------|-------|
| Machine | |
| CPU | |
| RAM | |
| OS | |
| Node.js | |
| npm | |
| Chrome | |
| Lighthouse CLI | |
| Date | |

## Monolith Baseline

### Build Time
| Run | Real time (s) |
|-----|---------------|
| 1   |               |
| 2   |               |
| 3   |               |
| **Median** | |

### Bundle Size
- Total: 
- Main chunk: 

### Lighthouse
| Run | TTI (ms) | FCP (ms) | LCP (ms) | Score |
|-----|----------|----------|----------|-------|
| 1   |          |          |          |       |
| 2   |          |          |          |       |
| 3   |          |          |          |       |
| **Median** | | | | |

### Memory
| Run | After login (MB) | One module (MB) |
|-----|-----------------|-----------------|
| 1   |                 |                 |
| 2   |                 |                 |
| 3   |                 |                 |
| **Median** | | |

## MFE Post-Migration

### Build Time
| Scenario | Run 1 | Run 2 | Run 3 | Median |
|----------|-------|-------|-------|--------|
| Full (cold) | | | | |
| Full (warm) | | | | |
| Sequential | | | | |
| Affected | | | | |

### Bundle Size Per Module
| Module | remoteEntry (KB) | Total (KB) |
|--------|------------------|------------|
| shell | | |
| einfo | | |
| eaktivnosti | | |
| epartneri | | |
| eizbori | | |
| eadmin | | |
| suprach | | |
| shared | | |
| **Total** | | |

### Lighthouse
| Run | TTI (ms) | FCP (ms) | LCP (ms) | Score |
|-----|----------|----------|----------|-------|
| 1   |          |          |          |       |
| 2   |          |          |          |       |
| 3   |          |          |          |       |
| **Median** | | | | |

### Memory
| Run | After login (MB) | One module (MB) |
|-----|-----------------|-----------------|
| 1   |                 |                 |
| 2   |                 |                 |
| 3   |                 |                 |
| **Median** | | |

### H4 — Deployment Independence
- Result: PASS / FAIL
```

---

## 6. Hypothesis Calculations

Use these formulas to calculate hypothesis results:

### H1 — Incremental Build Time (Target: ≥ 50% ↓)

```
H1 = ((Monolith_Full_Build - MFE_Affected_Build) / Monolith_Full_Build) × 100

Example:
H1 = ((5.419 - 13.16) / 5.419) × 100 = -142.9% (REJECTED - MFE affected is slower)
```

### H2 — Parallel CI/CD Build Time (Target: ≥ 30% ↓)

```
H2 = ((MFE_Sequential - MFE_Parallel) / MFE_Sequential) × 100

Example:
H2 = ((71.30 - 21.269) / 71.30) × 100 = 70.2% ✅ (CONFIRMED)
```

### H3 — Time to Interactive (Target: ≥ 25% ↓)

```
H3 = ((Monolith_TTI - MFE_TTI) / Monolith_TTI) × 100

Example:
H3 = ((7269 - 14491) / 7269) × 100 = -99.4% (REJECTED - TTI increased)
```

### H4 — Deployment Independence (Binary)

```
H4 = PASS if:
  - nx affected reports only changed module
  - Only changed module container needs rebuild
  - Other modules continue working
```

### H5 — Runtime Memory (Target: ≥ 20% ↓)

```
H5 = ((Monolith_Memory_OneModule - MFE_Memory_OneModule) / Monolith_Memory_OneModule) × 100

Example:
H5 = ((50 - 40) / 50) × 100 = 20% ✅ (CONFIRMED if ≥ 20%)
```

### H6 — Build Infrastructure Cost (Target: ≥ 25% ↓)

```
H6 = ((MFE_Cold_Build - MFE_Warm_Build) / MFE_Cold_Build) × 100

Example:
H6 = ((21.269 - 1.11) / 21.269) × 100 = 94.8% ✅ (CONFIRMED)
```

---

## Summary Table Template

| ID | Hypothesis | Baseline | MFE | Change | Threshold | Outcome |
|----|------------|----------|-----|--------|-----------|---------|
| H1 | Incremental build ↓ 50% | | | | ≥ 50% ↓ | |
| H2 | Parallel CI/CD ↓ 30% | | | | ≥ 30% ↓ | |
| H3 | TTI ↓ 25% | | | | ≥ 25% ↓ | |
| H4 | Independent deploy | | | | Binary | |
| H5 | Memory ↓ 20% | | | | ≥ 20% ↓ | |
| H6 | Build infra ↓ 25% | | | | ≥ 25% ↓ | |

---

## Troubleshooting

### Nx commands hang or timeout

```bash
# Kill Nx daemon and retry
pkill -f "nx daemon"
NX_DAEMON=false npx nx ...
```

### Lighthouse fails with Chrome errors

```bash
# Use additional Chrome flags
lighthouse http://localhost:5173 \
  --chrome-flags="--headless --no-sandbox --disable-gpu --disable-dev-shm-usage"
```

### Port already in use

```bash
# Kill processes on specific ports
lsof -ti :3001,:3002,:3003,:3004,:3005,:3006,:5173 | xargs kill -9
```

### Nx cache not clearing

```bash
# Nuclear option - clear everything
rm -rf .nx/ node_modules/.cache dist/
npx nx reset
```
