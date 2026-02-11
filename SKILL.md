---
name: teamcity
description: >
  Read-only TeamCity build inspector. Use when the user provides a TeamCity build URL
  or asks to check a build, show build failures, download artifacts, view build log,
  list matrix instances, check build problems, or list failed tests. Triggers on:
  TeamCity URLs, check this build, show build errors, download build artifacts,
  get build log, list matrix children, build problems, failed tests.
user-invocable: true
---

# TeamCity Build Reader

Read-only access to TeamCity builds, artifacts, logs, test results, and build problems via the REST API.

---

## Prerequisites

Before making any API call, verify the `TC_TOKEN` environment variable is set:

```bash
echo "${TC_TOKEN:?TC_TOKEN is not set. Set it to your TeamCity API token: export TC_TOKEN=your_token}"
```

If missing, tell the user:
> Set your TeamCity API token: `export TC_TOKEN=<your-token>`
> Generate one at: `https://<your-teamcity>/profile.html?item=accessTokens`

---

## SAFETY: READ-ONLY ACCESS ONLY

**This skill is strictly read-only.** Follow these rules without exception:

- Only use HTTP **GET** requests
- **NEVER** use POST, PUT, DELETE, or PATCH
- **NEVER** run builds, cancel builds, edit configurations, add tags, pin builds, mute problems, or perform any write operation
- **NEVER** call endpoints under `/app/rest/buildQueue`, `/app/rest/builds/{id}/tags`, or any write-capable endpoint
- If the user asks for a write operation, decline and explain this skill is read-only

---

## Parsing the Build URL

Extract `BASE_URL` and identify the URL type from the user-provided link.

### Format 1: Specific Build
URL: `https://{host}/buildConfiguration/{configId}/{buildId}`
- `BASE_URL` = `https://{host}`
- `BUILD_ID` = the numeric ID at the end
- Strip any query params (`?...`) or fragments (`#...`) from the path before parsing
- Example: `https://tc.example.com/buildConfiguration/MyProject_Build/5184404` → BUILD_ID=`5184404`

### Format 2: Build Configuration (no build ID)
URL: `https://{host}/buildConfiguration/{configId}` (last path segment is NOT numeric)
- `BASE_URL` = `https://{host}`
- `CONFIG_ID` = the build configuration identifier
- Strip query params and fragments
- Example: `https://tc.example.com/buildConfiguration/MyProject_Build#all-projects` → CONFIG_ID=`MyProject_Build`

### Format 3: Project
URL: `https://{host}/project/{projectId}`
- `BASE_URL` = `https://{host}`
- `PROJECT_ID` = the project identifier
- Strip query params and fragments
- Example: `https://tc.example.com/project/MyProject_Tests?mode=builds` → PROJECT_ID=`MyProject_Tests`

---

## Standard curl Headers

All REST API calls use these headers:

```bash
-H "Authorization: Bearer $TC_TOKEN" -H "Accept: application/json"
```

Always use `-s` (silent mode) and `-L` (follow redirects) for artifact downloads.

Exception: The build log endpoint (`/downloadBuildLog.html`) is not a REST endpoint. It only needs the `Authorization` header and returns plain text.

---

## Workflow

### For a specific build URL (Format 1):
1. Fetch build details (Operation 1)
2. If `composite: true` in response → this is a **matrix/composite build**. Summarize it and offer to list child builds.
3. If `agent` field exists → this is a **regular build**. Show details.
4. If `status` is `FAILURE` → proactively offer to show problems, failed tests, or build log.

### For a build configuration URL (Format 2):
1. List recent builds for that configuration (Operation 1b)
2. Present as a table and offer to inspect a specific build

### For a project URL (Format 3):
1. List build configurations in the project (Operation 1c)
2. Present as a table and offer to drill into a specific configuration

---

## API Operations

### 1. Get Build Details

```bash
curl -s -H "Authorization: Bearer $TC_TOKEN" -H "Accept: application/json" \
  "${BASE_URL}/app/rest/builds/id:${BUILD_ID}"
```

**Present these fields:**
- Build number, status, statusText, state
- Branch name
- Build configuration name and ID (`buildType.name`, `buildType.id`)
- Start date, finish date, duration
- Triggered by (`triggered.type`, `triggered.user.name`)
- Agent name (`agent.name`) — only for regular builds
- Tags (`tags.tag[].name`) — if present

**Detect build type:**
- `composite: true` → matrix/composite build → note child count from `snapshot-dependencies.count`
- `matrixConfiguration` field present → matrix build specifically
- `agent` field present → regular build

### 1b. List Recent Builds for a Configuration

```bash
curl -s -H "Authorization: Bearer $TC_TOKEN" -H "Accept: application/json" \
  "${BASE_URL}/app/rest/builds?locator=buildType:(id:${CONFIG_ID}),count:20"
```

Present as a table: build number, build ID, status, branch, finish date.

### 1c. List Build Configurations in a Project

```bash
curl -s -H "Authorization: Bearer $TC_TOKEN" -H "Accept: application/json" \
  "${BASE_URL}/app/rest/buildTypes?locator=project:(id:${PROJECT_ID})"
```

Present as a table: configuration name, configuration ID.

### 2. List Matrix/Composite Children

```bash
curl -s -H "Authorization: Bearer $TC_TOKEN" -H "Accept: application/json" \
  "${BASE_URL}/app/rest/builds?locator=snapshotDependency:(to:(id:${BUILD_ID})),count:500"
```

If the response `count` equals 500, there are more pages. Fetch next page with `start:500`.

Present as a table: build ID, build config name (`buildTypeId`), status, web URL. Summarize counts: total, success, failed.

To get only failed children, add `status:FAILURE` to the locator:
```bash
curl -s -H "Authorization: Bearer $TC_TOKEN" -H "Accept: application/json" \
  "${BASE_URL}/app/rest/builds?locator=snapshotDependency:(to:(id:${BUILD_ID})),status:FAILURE,count:500"
```

### 3. List Artifacts

**Root level:**
```bash
curl -s -H "Authorization: Bearer $TC_TOKEN" -H "Accept: application/json" \
  "${BASE_URL}/app/rest/builds/id:${BUILD_ID}/artifacts/children/"
```

**Subdirectory:**
```bash
curl -s -H "Authorization: Bearer $TC_TOKEN" -H "Accept: application/json" \
  "${BASE_URL}/app/rest/builds/id:${BUILD_ID}/artifacts/children/${SUBPATH}"
```

**Response structure:**
- Directories: have `children.href` field, no `size` or `content` fields
- Files: have `content.href` and `size` fields, no `children` field

Present as a file tree with sizes for files. Recursively list subdirectories if the tree is small (< 20 items total), otherwise list one level at a time.

### 4. Download a Specific Artifact

```bash
mkdir -p /tmp/teamcity-artifacts/${BUILD_ID}
curl -sL -H "Authorization: Bearer $TC_TOKEN" \
  "${BASE_URL}/app/rest/builds/id:${BUILD_ID}/artifacts/content/${ARTIFACT_PATH}" \
  -o "/tmp/teamcity-artifacts/${BUILD_ID}/${FILENAME}"
```

Note: `-L` is required to follow redirects (TeamCity may redirect artifact downloads).

- For text files under 200 lines, read and show content inline after downloading
- For binary/large files, just confirm the download path and file size
- Always tell the user the exact path where the file was saved

### 5. Download All Artifacts as ZIP

```bash
mkdir -p /tmp/teamcity-artifacts/${BUILD_ID}
curl -sL -H "Authorization: Bearer $TC_TOKEN" \
  "${BASE_URL}/app/rest/builds/id:${BUILD_ID}/artifacts/archived/" \
  -o "/tmp/teamcity-artifacts/${BUILD_ID}/artifacts.zip"
```

Report the file size and saved path.

### 6. List Build Problems

**Step 1 — Get problem list:**
```bash
curl -s -H "Authorization: Bearer $TC_TOKEN" -H "Accept: application/json" \
  "${BASE_URL}/app/rest/problemOccurrences?locator=build:(id:${BUILD_ID})"
```

If `count` is 0, report "No problems found."

**Step 2 — For each problem, fetch details** (the list only returns summary; `details` field requires individual fetch):
```bash
curl -s -H "Authorization: Bearer $TC_TOKEN" -H "Accept: application/json" \
  "${BASE_URL}/app/rest/problemOccurrences/${PROBLEM_ID}"
```

Where `PROBLEM_ID` is the `id` field from each item in the list (e.g. `build:(id:5185001),problem:(id:63764)`). URL-encode the ID value.

Present each problem: type (`TC_BUILD_STATUS`, `TC_EXIT_CODE`, `TC_ERROR_MESSAGE`), identity, details text.

### 7. List Failed Tests

```bash
curl -s -H "Authorization: Bearer $TC_TOKEN" -H "Accept: application/json" \
  "${BASE_URL}/app/rest/testOccurrences?locator=build:(id:${BUILD_ID}),status:FAILURE,count:100"
```

If `count` in response equals 100, note there may be more. Use `start:100` for the next page.

Present as a list: test name, duration, details (if present).

### 8. Get Build Log

The build log is NOT available via the REST API. Use the `/downloadBuildLog.html` endpoint instead.

**Preview (first 500 lines):**
```bash
curl -s -H "Authorization: Bearer $TC_TOKEN" \
  "${BASE_URL}/downloadBuildLog.html?buildId=${BUILD_ID}" | head -n 500
```

**Save full log to file:**
```bash
mkdir -p /tmp/teamcity-artifacts/${BUILD_ID}
curl -s -H "Authorization: Bearer $TC_TOKEN" \
  "${BASE_URL}/downloadBuildLog.html?buildId=${BUILD_ID}" \
  -o "/tmp/teamcity-artifacts/${BUILD_ID}/build.log"
```

Always start with the preview. If the user needs more, save the full log and tell them the file path.

### 9. Get Resulting Properties

```bash
curl -s -H "Authorization: Bearer $TC_TOKEN" -H "Accept: application/json" \
  "${BASE_URL}/app/rest/builds/id:${BUILD_ID}/resulting-properties"
```

Present as a key-value table. These are build parameters and their resolved values after the build ran.

---

## Formatting Guidelines

- **Never dump raw JSON.** Always extract relevant fields and present in readable format.
- Use **markdown tables** for tabular data (child builds, artifacts, test failures, properties).
- Use **bullet lists** for build details.
- For matrix builds, always include a summary line: e.g. "192 succeeded, 7 failed out of 199 total."
- When a build has `FAILURE` status, proactively suggest: "Would you like to see the build problems, failed tests, or build log?"
- Truncate long values (e.g. commit SHAs to 8 chars, long test names with ellipsis).

---

## Pagination

TeamCity defaults to 100 items per page. To handle large result sets:

- Use `count:N` in the locator to request more items (up to 500 per request)
- Use `start:N` to skip items for the next page
- If the response `count` equals your requested `count`, there are likely more items
- Check for `nextHref` in the response as a pagination indicator

---

## Error Handling

| HTTP Status | Meaning | Action |
|-------------|---------|--------|
| 401 | Invalid or expired token | Tell user to check `TC_TOKEN` |
| 403 | Insufficient permissions | Build config may require different access rights |
| 404 | Build/resource not found | Verify the URL was parsed correctly; the build may have been deleted |
| Connection error | Server unreachable | Check if the TeamCity instance is accessible |
