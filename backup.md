```bash
#!/bin/bash

cd "C:/repos/x" || exit 1
BACKUP_BASE_DIR="C:/_personal/backup/bk_desktop"

BRANCH_NAME=$(git branch --show-current)
DATE=$(date +"%Y%m%d")
TIME=$(date +"%H%M%S")
BACKUP_DIR="$BACKUP_BASE_DIR/$DATE/$BRANCH_NAME/${BRANCH_NAME}_${DATE}_${TIME}"
mkdir -p "$BACKUP_DIR"

STATUS_LOG="$BACKUP_DIR/__git_status.txt"
COMMIT_LOG="$BACKUP_DIR/__git_log.txt"
DIFF_LIST_LOG="$BACKUP_DIR/__backup_list.txt"
TEMP_FILE="$BACKUP_DIR/_temp.txt"

git status -sb > "$STATUS_LOG"
git log --no-merges --pretty=format:'%h %ad %s %an <%ae>' --date=format:'%Y/%m/%d %H:%M' develop..HEAD > "$COMMIT_LOG"

git ls-files --others --exclude-standard > "$TEMP_FILE"
git diff --name-only --cached >> "$TEMP_FILE"
git diff --name-only >> "$TEMP_FILE"
git diff --name-only develop..HEAD >> "$TEMP_FILE"
sort "$TEMP_FILE" | uniq > "$DIFF_LIST_LOG"
cat "$DIFF_LIST_LOG" | xargs -I{} bash -c 'echo "バックアップ: {}"; cp --parents "{}" "'"$BACKUP_DIR"'"'

WIN_PATH=$(cygpath -w "$BACKUP_DIR")
explorer "$WIN_PATH"

read -n 1 -s -r -p "何かキーを押すと終了します..."
echo
```
25
07
15