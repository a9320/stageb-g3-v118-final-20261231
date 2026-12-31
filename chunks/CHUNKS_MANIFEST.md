# CHUNKS_MANIFEST · givegpt.rar · base64 分块（11 块）

**目标文件**：`givegpt.rar`，65099 字节，SHA-256 `622a165d3b3bb0393148ca6d390d66fc50a6734442fba76c0fe3933a40eae5bf`。
**拼法**：按 part01 → part11 顺序，把每个 `chunks/partNN.txt` 的全部文本原样（无换行、无空白）依次拼接，
得到 86800 个字符的 base64 串；`base64.b64decode(...)` 后应为 65099 字节且 sha256 一致。
每块长度是 4 的倍数，可单独解码。

| 块 | 字符数 | 文本 sha256 | 解码字节数 | 解码后 sha256 |
|---|---|---|---|---|
| `part01.txt` | 8000 | `1f8005ade2d1f113f3e98fd2b8e6a6702b75bb78099ce5267059a989313a3063` | 6000 | `6924b027ce0daf02b3cab0f1e9ac17870e67203ed80fb922d9a1a0e6f26ddf8d` |
| `part02.txt` | 8000 | `3d7f1fc63e43a16c5abb6e14b15490c53767231c421db9eafccaad00ee69628c` | 6000 | `acbc37702cfe5f5f32cf878bd12ac88e6b2e25db2120c3cc5e32bf5dc43ae48c` |
| `part03.txt` | 8000 | `38ca3d031e4573c5500801c321b1d1e2b53237328262711ca3845708999d3964` | 6000 | `ab8461b166301476207e8ac1bf9667cd2056a4dfe06317f60c4c81c5a073a5bc` |
| `part04.txt` | 8000 | `3aca9bcacafc94b02416ecb2e3ca94cd811a1fa193774c377b5c992a23659fc8` | 6000 | `18d5b5747537ec83989925cb3d2f858a4e65d19c3cf98c20cbcb95bc4fe4a83d` |
| `part05.txt` | 8000 | `c06916458b88b22ba4684d59adcb17f8f4fb184f210fd13848a43c85dee5247b` | 6000 | `9658a16820eda871dbe5d94a53345b9cdfcfae7e7cada04e086f2e3cd7a40cca` |
| `part06.txt` | 8000 | `c101dc66d8c107e718a8eeb11cbf6d2546d594a73743b061c67acf7ee3f5ebe5` | 6000 | `845bee4d96fb9eeb25526dca6847b280fe455735adf8d70bb49d13e48046c531` |
| `part07.txt` | 8000 | `0ff8eb17a018986923330050b72ecca81add21c6f6006adec75df86f2ba39601` | 6000 | `c3b9ce92763fd4e5d9710a6567f6c8e6cd47132568f6bd4e353db40ffea85f82` |
| `part08.txt` | 8000 | `5acd824d310f7fc4e80fe6e9d8bed5855da65822f5c77f0f1b0750243c5cc62b` | 6000 | `0e015616965b95b95c1f916ea988de6750606c159c976b0fcd373e5c826a5a29` |
| `part09.txt` | 8000 | `f9e6e5d1e1b0d3d690f6d803333e57da8dbe1c96ec5efd0294c4366087d671e6` | 6000 | `beb76a193103f85b869c6286f71286382885d58b003d57deedabbdbdd4318f3c` |
| `part10.txt` | 8000 | `d049c65cee279f08cf3a3a7dfcf7d2cf00ae97d7b494d206cbd76c78fd3dab72` | 6000 | `f0dea15bbf6f63038f3d307a5f9cca382425bfd85af88164e25dc58fb94a7e26` |
| `part11.txt` | 6800 | `ac628398426d0a55ac3fb6728894f37015fc7e1986c50066ed66c1959d3e483f` | 5099 | `dd1229b2d769ecb612587349711c28fa0f000f52ba9bcb561551657ba5697b5e` |

## 机器可读清单（JSON；顺序即拼接顺序）

```json
[{"part": "part01.txt", "chars": 8000, "text_sha256": "1f8005ade2d1f113f3e98fd2b8e6a6702b75bb78099ce5267059a989313a3063", "decoded_bytes": 6000, "decoded_sha256": "6924b027ce0daf02b3cab0f1e9ac17870e67203ed80fb922d9a1a0e6f26ddf8d"}, {"part": "part02.txt", "chars": 8000, "text_sha256": "3d7f1fc63e43a16c5abb6e14b15490c53767231c421db9eafccaad00ee69628c", "decoded_bytes": 6000, "decoded_sha256": "acbc37702cfe5f5f32cf878bd12ac88e6b2e25db2120c3cc5e32bf5dc43ae48c"}, {"part": "part03.txt", "chars": 8000, "text_sha256": "38ca3d031e4573c5500801c321b1d1e2b53237328262711ca3845708999d3964", "decoded_bytes": 6000, "decoded_sha256": "ab8461b166301476207e8ac1bf9667cd2056a4dfe06317f60c4c81c5a073a5bc"}, {"part": "part04.txt", "chars": 8000, "text_sha256": "3aca9bcacafc94b02416ecb2e3ca94cd811a1fa193774c377b5c992a23659fc8", "decoded_bytes": 6000, "decoded_sha256": "18d5b5747537ec83989925cb3d2f858a4e65d19c3cf98c20cbcb95bc4fe4a83d"}, {"part": "part05.txt", "chars": 8000, "text_sha256": "c06916458b88b22ba4684d59adcb17f8f4fb184f210fd13848a43c85dee5247b", "decoded_bytes": 6000, "decoded_sha256": "9658a16820eda871dbe5d94a53345b9cdfcfae7e7cada04e086f2e3cd7a40cca"}, {"part": "part06.txt", "chars": 8000, "text_sha256": "c101dc66d8c107e718a8eeb11cbf6d2546d594a73743b061c67acf7ee3f5ebe5", "decoded_bytes": 6000, "decoded_sha256": "845bee4d96fb9eeb25526dca6847b280fe455735adf8d70bb49d13e48046c531"}, {"part": "part07.txt", "chars": 8000, "text_sha256": "0ff8eb17a018986923330050b72ecca81add21c6f6006adec75df86f2ba39601", "decoded_bytes": 6000, "decoded_sha256": "c3b9ce92763fd4e5d9710a6567f6c8e6cd47132568f6bd4e353db40ffea85f82"}, {"part": "part08.txt", "chars": 8000, "text_sha256": "5acd824d310f7fc4e80fe6e9d8bed5855da65822f5c77f0f1b0750243c5cc62b", "decoded_bytes": 6000, "decoded_sha256": "0e015616965b95b95c1f916ea988de6750606c159c976b0fcd373e5c826a5a29"}, {"part": "part09.txt", "chars": 8000, "text_sha256": "f9e6e5d1e1b0d3d690f6d803333e57da8dbe1c96ec5efd0294c4366087d671e6", "decoded_bytes": 6000, "decoded_sha256": "beb76a193103f85b869c6286f71286382885d58b003d57deedabbdbdd4318f3c"}, {"part": "part10.txt", "chars": 8000, "text_sha256": "d049c65cee279f08cf3a3a7dfcf7d2cf00ae97d7b494d206cbd76c78fd3dab72", "decoded_bytes": 6000, "decoded_sha256": "f0dea15bbf6f63038f3d307a5f9cca382425bfd85af88164e25dc58fb94a7e26"}, {"part": "part11.txt", "chars": 6800, "text_sha256": "ac628398426d0a55ac3fb6728894f37015fc7e1986c50066ed66c1959d3e483f", "decoded_bytes": 5099, "decoded_sha256": "dd1229b2d769ecb612587349711c28fa0f000f52ba9bcb561551657ba5697b5e"}]
```

