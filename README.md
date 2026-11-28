# A1 公開訊號紀錄

- `rules/A1_v1.md`：規則全文（第一則訊號前就已 commit）
- `rules/GATES.md`：判斷規則是否有效的四條門檻
- `signals.jsonl`：全部紀錄，一行一筆，只會新增、不會修改

## 自己驗證紀錄沒被改過

每一行都有 `prev_hash`，等於前一行文字的 SHA-256（第一行是 64 個 0）。改動或刪掉任何一行，後面的 `prev_hash` 就會對不上。

用 Python 驗證：

```python
import hashlib, json
prev = '0' * 64
for i, line in enumerate(open('signals.jsonl', encoding='utf-8').read().splitlines(), 1):
    rec = json.loads(line)
    assert rec['no'] == i and rec['prev_hash'] == prev, f'第 {i} 行對不上'
    prev = hashlib.sha256(line.encode('utf-8')).hexdigest()
print('雜湊鏈完整')
```

每則訊號另外有兩個獨立時間戳：Telegram 公開頻道的發文時間，以及這個 repo 的 commit 時間。

紀錄類型：`signal`（觸發）、`settle`（7 天後結算）、`gap`（Bot 停機、沒判斷的日子）、`correction`（更正，原紀錄不刪）。

規則觸發紀錄，不是買賣建議。過去紀錄不代表未來。
