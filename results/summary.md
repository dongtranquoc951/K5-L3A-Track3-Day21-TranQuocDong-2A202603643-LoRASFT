# Kết quả bước 3

| run | contract | mode | pass^1 | pass^k | format | prompt tok/call | tok/solved | label |
|---|---|---|---|---|---|---|---|---|
| base-tool-zero | tool | zero | 0.40 | 0.40 | 1.00 | 948 | 4556 | live |
| base-tool-few | tool | few | 0.60 | 0.60 | 1.00 | 1906 | 6444 | live |
| base-sql-few | sql | few | 0.33 | 0.20 | 0.73 | 471 | 1529 | live |
| adapted-tool-zero | tool | zero | 0.80 | 0.80 | 1.00 | 957 | 2468 | live |
| adapted-sql-few | sql | few | 0.47 | 0.40 | 1.00 | 471 | 1096 | live |

```json
{
 "trained_contract": "tool",
 "best_base_prompt": "few",
 "k": 3,
 "pass_k": {
  "base_best": 0.6,
  "adapted": 0.8
 },
 "tokens_per_solved": {
  "base_best": 6444,
  "adapted": 2468
 },
 "regression": {
  "contract": "sql",
  "base": 0.2,
  "adapted": 0.4,
  "delta": 0.2
 }
}
```
