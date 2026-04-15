---
name: seafile-cli
description: Manage Seafile cloud storage via CLI and API - sync, download, upload, and share files for personal cloud and data synchronization.
version: 2.1.0
author: Hermes Agent
license: MIT
metadata:
  hermes:
    tags: [Seafile, Cloud-Storage, File-Sync, CLI, API, Backup, Sharing]
    related_skills: []
---

# Seafile CLI & API Skill

Manage Seafile cloud storage from command line and REST API. For personal cloud storage and data synchronization between machines.

## Quick Reference

**Server**: `https://box.nju.edu.cn`
**User**: `502024230095`
**Token**: `6394b9c7dd7fb82eb2d37baebe81ef71c0dc7d44`

---

## Part 1: seaf-cli (同步客户端)

### Initialize & Start

```bash
# First time setup
mkdir -p ~/seafile-client
seaf-cli init -d ~/seafile-client
seaf-cli start

# Check daemon
seaf-cli status
```

### List Libraries

```bash
# List remote libraries (use -T for token auth)
seaf-cli list-remote -s https://box.nju.edu.cn -u 502024230095 -T <token>

# List locally synced libraries
seaf-cli list
```

### Download & Sync

```bash
# Download library to new folder
seaf-cli download -l <library-id> -s https://box.nju.edu.cn -d <parent-dir> -u 502024230095 -T <token>

# Sync library to existing folder
seaf-cli sync -l <library-id> -s https://box.nju.edu.cn -d <existing-folder> -u 502024230095 -T <token>

# Stop syncing (keeps local files)
seaf-cli desync -d <local-folder>
```

### Create Library

```bash
# Create new library
seaf-cli create -n "Library Name" -t "Description" -s https://box.nju.edu.cn -u 502024230095 -T <token>

# Create encrypted library
seaf-cli create -n "Secret" -t "Encrypted" -e "password" -s https://box.nju.edu.cn -u 502024230095 -T <token>
```

### Configuration

```bash
# Skip SSL verification (self-signed certs)
seaf-cli config -k disable_verify_certificate -v true

# Speed limits (bytes/sec, 1MB = 1000000)
seaf-cli config -k upload_limit -v 1000000
seaf-cli config -k download_limit -v 1000000
```

### Status Values

| Status | Meaning |
|--------|---------|
| `synchronized` | Local matches remote |
| `committing` | Indexing local files |
| `initializing` | Fetching sync info |
| `downloading file list` | Getting file list |
| `downloading files` | Downloading (progress shown) |
| `uploading` | Uploading (progress shown) |
| `error` | Error (see message) |

---

## Part 2: REST API (精细操作)

API 文档: https://seafile-api.readme.io/reference

### Authentication

```bash
# Get account token (替代密码)
TOKEN=$(curl -s -X POST 'https://box.nju.edu.cn/api2/auth-token/' \
  -H 'Content-Type: application/json' \
  -d '{"username":"502024230095","password":"<password>"}' | \
  jq -r '.token')

# Use token in requests
curl -H "Authorization: Token $TOKEN" ...
```

### List Libraries (API)

```bash
# Get all libraries
curl -s "https://box.nju.edu.cn/api2/repos/" \
  -H "Authorization: Token <token>" | jq
```

### Browse Files (API)

```bash
# List directory contents
curl -s "https://box.nju.edu.cn/api2/repos/<repo-id>/dir/?p=/<path>" \
  -H "Authorization: Token <token>" | jq

# Get file info
curl -s "https://box.nju.edu.cn/api2/repos/<repo-id>/file/?p=/<filepath>" \
  -H "Authorization: Token <token>" | jq
```

### Search Files (API)

Search across all libraries for files matching a query. Useful for locating files without knowing which library they're in.

```bash
# Search for keyword in all libraries
curl -s "https://box.nju.edu.cn/api2/search/?q=<keyword>" \
  -H "Authorization: Token <token>" | jq

# Example: find patent-related files
curl -s "https://box.nju.edu.cn/api2/search/?q=专利" \
  -H "Authorization: Token <token>" | jq

# Search returns JSON with:
# - total: number of matches
# - results: array of {repo_id, fullpath, name, is_dir, size, last_modified, repo_name, ...}
# - has_more: boolean for pagination
```

**Tips:**
- Use Chinese keywords for Chinese filenames
- `patent` (English) may not match Chinese filenames
- Combine with directory browsing to explore found paths
- Search results include repo_id, so you can directly browse that library

### Download File (API)

```bash
# Get download link (returns temporary URL)
DOWNLOAD_URL=$(curl -s "https://box.nju.edu.cn/api2/repos/<repo-id>/file/?p=/<filepath>" \
  -H "Authorization: Token <token>" | jq -r '.')

# Download file (URL is quoted, remove quotes)
curl -L -o <local-file> "${DOWNLOAD_URL//\"/}"

# Or in one step:
curl -L -o <local-file> \
  $(curl -s "https://box.nju.edu.cn/api2/repos/<repo-id>/file/?p=/<filepath>" \
  -H "Authorization: Token <token>" | tr -d '"')
```

### Upload File (API)

```bash
# Get upload link
UPLOAD_URL=$(curl -s "https://box.nju.edu.cn/api2/repos/<repo-id>/upload-link/" \
  -H "Authorization: Token <token>" | jq -r '.')

# Upload file
curl -X POST "${UPLOAD_URL//\"/}" \
  -H "Authorization: Token <token>" \
  -F "file=@<local-file>" \
  -F "filename=<remote-name>" \
  -F "parent_dir=/"
```

### Create Directory (API)

```bash
curl -X POST "https://box.nju.edu.cn/api2/repos/<repo-id>/dir/?p=/<new-dir>" \
  -H "Authorization: Token <token>" \
  -H "Content-Type: application/json" \
  -d '{"operation":"mkdir"}'
```

### Delete File/Directory (API)

```bash
curl -X DELETE "https://box.nju.edu.cn/api2/repos/<repo-id>/file/?p=/<filepath>" \
  -H "Authorization: Token <token>"

curl -X DELETE "https://box.nju.edu.cn/api2/repos/<repo-id>/dir/?p=/<dirpath>" \
  -H "Authorization: Token <token>"
```

### Create Share Link (API)

```bash
curl -X POST "https://box.nju.edu.cn/api/v2.1/share-links/" \
  -H "Authorization: Token <token>" \
  -H "Content-Type: application/json" \
  -d '{
    "repo_id": "<repo-id>",
    "path": "/<filepath>",
    "expire_days": 7,
    "password": "optional-password"
  }'
```

### Get Repo Info (API)

```bash
curl -s "https://box.nju.edu.cn/api2/repos/<repo-id>/" \
  -H "Authorization: Token <token>" | jq
```

---

## Part 3: Common Workflows

### Workflow 1: Download specific file from server

```bash
# Option A: Use API (single file, no sync needed)
curl -L -o ~/Downloads/app.apk \
  $(curl -s "https://box.nju.edu.cn/api2/repos/<repo-id>/file/?p=/path/to/file.apk" \
  -H "Authorization: Token <token>" | tr -d '"')

# Option B: Use CLI (sync whole library)
seaf-cli download -l <repo-id> -s https://box.nju.edu.cn -d ~/Downloads -u <user> -T <token>
ls ~/Downloads/<lib-name>/path/to/file.apk
```

### Workflow 2: Upload file to server

```bash
# Get upload link
UPLOAD_URL=$(curl -s "https://box.nju.edu.cn/api2/repos/<repo-id>/upload-link/" \
  -H "Authorization: Token <token>" | tr -d '"')

# Upload
curl -X POST "$UPLOAD_URL" \
  -H "Authorization: Token <token>" \
  -F "file=@./local-file.txt" \
  -F "filename=remote-file.txt" \
  -F "parent_dir=/"
```

### Workflow 3: Browse library contents

```bash
# List root
curl -s "https://box.nju.edu.cn/api2/repos/<repo-id>/dir/?p=/" \
  -H "Authorization: Token <token>" | jq '.[] | {name, type}'

# List subdirectory
curl -s "https://box.nju.edu.cn/api2/repos/<repo-id>/dir/?p=/Documents" \
  -H "Authorization: Token <token>" | jq
```

### Workflow 4: Share file with others

```bash
# Create 7-day share link
SHARE_LINK=$(curl -s -X POST "https://box.nju.edu.cn/api/v2.1/share-links/" \
  -H "Authorization: Token <token>" \
  -H "Content-Type: application/json" \
  -d '{"repo_id":"<repo-id>","path":"/file.pdf","expire_days":7}' | jq -r '.link')

echo "Share this: $SHARE_LINK"
```

### Workflow 5: Find files when you don't know the library

When you don't know which library contains a file, use the search API first, then browse.

```bash
# 1. Search for keyword (use Chinese for Chinese filenames)
RESULTS=$(curl -s "https://box.nju.edu.cn/api2/search/?q=专利" \
  -H "Authorization: Token <token>")

# 2. Check results count and details
echo "$RESULTS" | jq '{total: .total, has_more: .has_more}'
echo "$RESULTS" | jq '.results[] | {repo_name, fullpath, name, is_dir, last_modified}'

# 3. Extract repo_id and path from first match
REPO_ID=$(echo "$RESULTS" | jq -r '.results[0].repo_id')
FILE_PATH=$(echo "$RESULTS" | jq -r '.results[0].fullpath')

# 4. Browse that directory for more context
curl -s "https://box.nju.edu.cn/api2/repos/$REPO_ID/dir/?p=$(dirname \"$FILE_PATH\")" \
  -H "Authorization: Token <token>" | jq '.[] | {name, type, size}'
```

**Real example: finding patent documents**
```bash
# Search for "专利" returns:
# - repo_id: b125a00c-d674-4093-b910-7838ff27654e
# - fullpath: /Academic/VisionLab/AI拍照助手/专利/
# - repo_name: Sync

# Then browse that directory to see all patent files:
curl -s "https://box.nju.edu.cn/api2/repos/b125a00c-d674-4093-b910-7838ff27654e/dir/?p=/Academic/VisionLab/AI拍照助手/专利" \
  -H "Authorization: Token <token>" | jq '.[] | {name, type, size}'
```

**Tips:**
- Search returns `repo_id` — use it directly without listing all libraries
- Use `is_dir: true` results to find containing folders
- Chinese keywords work better for Chinese filenames (`专利` vs `patent`)
- Combine multiple keyword searches if first attempt yields no results

---

## Part 4: Helper Functions

### seafile_get_token
```bash
# Get/refresh account token
seafile_get_token() {
  curl -s -X POST "https://box.nju.edu.cn/api2/auth-token/" \
    -H "Content-Type: application/json" \
    -d '{"username":"502024230095","password":"<password>"}' | jq -r '.token'
}
```

### seafile_download
```bash
# Download file by path
seafile_download() {
  local repo_id=$1
  local remote_path=$2
  local local_file=$3
  
  curl -L -o "$local_file" \
    $(curl -s "https://box.nju.edu.cn/api2/repos/$repo_id/file/?p=$remote_path" \
    -H "Authorization: Token $SEAFILE_TOKEN" | tr -d '"')
}
```

### seafile_list
```bash
# List directory contents
seafile_list() {
  local repo_id=$1
  local path=${2:-/}
  
  curl -s "https://box.nju.edu.cn/api2/repos/$repo_id/dir/?p=$path" \
    -H "Authorization: Token $SEAFILE_TOKEN" | jq '.[] | {name, type, size}'
}
```

---

## Library IDs Reference

| Name | ID |
|------|-----|
| Sync | b125a00c-d674-4093-b910-7838ff27654e |
| zotero | fb5795ca-9c28-4f27-8b06-488aa3a06464 |
| Cloud | 1129833d-73c6-4d2b-8e1a-82abd30ef05c |
| Share | e99bd218-4b0e-4e04-85ff-dd9a6fd6c4e4 |
| 私人资料库 | 6b925729-600b-4b45-8a71-8324e293f78e |
| 毕设专用 | 156c1b78-6723-460f-8359-23fc55e7d69f |
| 享做笔记 | c1a92168-9413-4fe4-bf5d-4d1de01d4fea |
| mpeg-pcc-tmc13 | cf25015e-0b4d-4ca0-a100-3c33b4d488c1 |
| PCC Dataset | 8466df84-49f3-471a-8d22-6ddc7d210479 |
| PCC | ecd7d7b4-0508-46f8-add4-89a75f79d18f |
| AI引导拍照 | ec340625-49f2-4de8-bf67-6b2787f67de9 |
| 运镜 - 手机表盘 | 9b5e0589-662a-43b9-9af0-940404ed7bbb |
| 南京大学开放资料库 | cdf610c6-8db9-4389-91d4-4de46e57b8d0 |

---

## Troubleshooting

| Problem | Solution |
|---------|----------|
| `AppImages require FUSE` | `sudo apt install libfuse2` or extract with `--appimage-extract` |
| `data directory already used` | `seaf-cli stop && seaf-cli start` |
| Password prompt fails | Always use `-T <token>` for non-interactive |
| SSL certificate error | `seaf-cli config -k disable_verify_certificate -v true` |
| Download returns quoted URL | Strip quotes: `${URL//\"/}` or use `tr -d '"'` |
| API returns 401 | Token expired, get new token |
| Search returns 0 results | Try Chinese keywords; filenames may be in Chinese |
| Large library sync slow | Use API to download specific files instead |

---

## Tips

- **seaf-cli vs API**: Use seaf-cli for folder sync, API for single file operations
- **Token vs Password**: Token is safer, doesn't expire with password changes
- **Download URL**: API returns quoted URLs, always strip quotes before download
- **Library IDs**: Get from `seaf-cli list-remote` or web UI URL
- **Large files**: Use API upload with chunked transfer for files > 100MB
- **Search first**: When unsure which library contains a file, use the search API (`/api2/search/?q=`) before syncing entire libraries
