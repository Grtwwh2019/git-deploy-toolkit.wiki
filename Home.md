root='/u02/app/fpms'
{
  IFS= read -r header
  while IFS=$'\t' read -r op old new oldmode newmode rel; do
    path="$root/$rel"
    if [[ "$op" == A ]]; then
      if [[ -e "$path" || -L "$path" ]]; then
        printf '新增路径已存在  %s\n' "$rel"
      fi
    elif [[ ! -f "$path" || -L "$path" ]]; then
      printf '%s 文件缺失或类型不符  %s\n' "$op" "$rel"
    elif actual=$(sha256sum < "$path"); then
      if [[ "${actual%% *}" != "$old" ]]; then
        printf '%s 生产旧内容不符  %s\n' "$op" "$rel"
      fi
    else
      printf '%s 文件无法读取  %s\n' "$op" "$rel"
    fi
  done
} < manifest.tsv