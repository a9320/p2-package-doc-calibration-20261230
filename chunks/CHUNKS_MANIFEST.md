# CHUNKS_MANIFEST · givegpt.rar · base64 分块（4 块）

**目标文件**：`givegpt.rar`，19993 字节，SHA-256 `bb7addb68e6c9fd3c5045ee6c01c619f451b6f3b63d7adcf87f1b99cb630db6f`。
**拼法**：按 part01 → part04 顺序，把每个 `chunks/partNN.txt` 的全部文本原样（无换行、无空白）依次拼接，
得到 26660 个字符的 base64 串；`base64.b64decode(...)` 后应为 19993 字节且 sha256 一致。
每块长度是 4 的倍数，可单独解码。

| 块 | 字符数 | 文本 sha256 | 解码字节数 | 解码后 sha256 |
|---|---|---|---|---|
| `part01.txt` | 8000 | `59248fa81654972948fd1f8d13df0cae1c2bc75bbaffcfa5b1dda5d437af0fa9` | 6000 | `fd8405bf26905ba1a68f4d6303a6f55f879745d1c697989574e001064e8bd83f` |
| `part02.txt` | 8000 | `c8d71b14b3fca71c800cb5cdad156e810d5a35b8b67bd3235db8afc4bc06d007` | 6000 | `b52332abb122602f4188c08a47bcfe399afadc6e642dd1f824a38308668d2123` |
| `part03.txt` | 8000 | `9d98dc142adf9e564b76dd4987f136c9f862cddad9682171e4c443767d3d5183` | 6000 | `8b049c57f8d90fe7a94f42264526554b4a6322dfc510deaac91c639e2931ecc4` |
| `part04.txt` | 2660 | `ff972fdb7960368cd64f4c08bbfaf849069db5988ab3012514b42fdcf64dbb2b` | 1993 | `5326db0050af7677f2752c84090634acc3de7389a7807b96b6b6ed58f4de59c6` |

## 机器可读清单（JSON；顺序即拼接顺序）

```json
[{"part": "part01.txt", "chars": 8000, "text_sha256": "59248fa81654972948fd1f8d13df0cae1c2bc75bbaffcfa5b1dda5d437af0fa9", "decoded_bytes": 6000, "decoded_sha256": "fd8405bf26905ba1a68f4d6303a6f55f879745d1c697989574e001064e8bd83f"}, {"part": "part02.txt", "chars": 8000, "text_sha256": "c8d71b14b3fca71c800cb5cdad156e810d5a35b8b67bd3235db8afc4bc06d007", "decoded_bytes": 6000, "decoded_sha256": "b52332abb122602f4188c08a47bcfe399afadc6e642dd1f824a38308668d2123"}, {"part": "part03.txt", "chars": 8000, "text_sha256": "9d98dc142adf9e564b76dd4987f136c9f862cddad9682171e4c443767d3d5183", "decoded_bytes": 6000, "decoded_sha256": "8b049c57f8d90fe7a94f42264526554b4a6322dfc510deaac91c639e2931ecc4"}, {"part": "part04.txt", "chars": 2660, "text_sha256": "ff972fdb7960368cd64f4c08bbfaf849069db5988ab3012514b42fdcf64dbb2b", "decoded_bytes": 1993, "decoded_sha256": "5326db0050af7677f2752c84090634acc3de7389a7807b96b6b6ed58f4de59c6"}]
```

