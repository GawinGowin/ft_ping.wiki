# `set_socket_buff` の説明

## 1. 本物の ping のどこに該当実装があるか

iputils の実装は `ping_common.c` の `sock_setbufs()` 関数（443行目）。  
呼び出し元は `ping.c:1034`：

```c
/* ping.c:1032-1034 */
hold = rts->datalen + 8;
hold += ((hold + 511) / 512) * (rts->optlen + 20 + 16 + 64 + 160);
sock_setbufs(rts, sock, hold);   /* ← ここで set_socket_buff 相当を呼ぶ */
```

ft_ping の実装との対応：

| iputils | ft_ping (`set_socket_buff`) | 意味 |
|---------|----------------------------|------|
| `sock_setbufs()` in `ping_common.c` | `set_socket_buff()` in `ping_loop.c` | 関数本体 |
| `rts->optlen + 20 + 16 + 64 + 160` | `IPV4_HEADER_SIZE(20) + 240` | オーバーヘッド定数（合計 260 で同じ） |
| `rts->sndbuf` | `config->sndbuf` | `-S` オプションの値 |
| `rts->preload` | `config->preload` | `-l` オプションの値 |

iputils の `optlen` は IP オプション（ルート記録等）のバイト数。  
ft_ping は IP オプション未対応なので `optlen=0` と固定し、`20 + 240 = 260` で統一している。

---

## 2. SO_SNDBUF / SO_RCVBUF とは何か

カーネルはソケットごとに**送信キュー**と**受信キュー**をメモリ上に持つ。

```
アプリ          カーネル                    ネットワーク
 │              │                            │
 │ sendto()───► │ [送信キュー SO_SNDBUF]──► │ NICへ
 │              │                            │
 │ recvmsg() ◄─ │ [受信キュー SO_RCVBUF] ◄─ │ NICから
```

- **SO_SNDBUF** : 送信キューの最大バイト数。  
  超えると `sendto()` がブロックまたは `ENOBUFS` で失敗する。
- **SO_RCVBUF** : 受信キューの最大バイト数。  
  溢れた受信パケットはカーネルが**黙って破棄**する（アプリに通知なし）。

`setsockopt` で指定した値をカーネルが**2倍**して実際のバッファサイズとする実装が多い  
（内部管理用のオーバーヘッドを含むため）。  
`getsockopt` で読み直すと指定値の約 2 倍が返ってくることがある。

---

## 3. `send` の計算ロジック（なぜあの計算式か）

```c
size_t send = (size_t)(config->datalen + 8);
send += ((send + 511) / 512) * (IPV4_HEADER_SIZE + 240);
```

### ステップ① `datalen + 8`

```
ICMP エコーパケットの最小構成：

[ ICMP ヘッダ(8 byte) ][ データ(datalen byte) ]

合計 = datalen + 8
```

ICMP ヘッダは常に 8 バイト固定。

### ステップ② `((send + 511) / 512)` — 512 バイト単位への切り上げ

カーネルのソケットバッファはパケット単位ではなく **sk_buff 構造体**（Linux のネットワークバッファ）でメモリを管理する。  
sk_buff は実データのほかにヘッダ・メタデータを持つため、実際のメモリ消費は「ペイロードより大きい」。

`(send + 511) / 512` は「512 バイト単位で何個 sk_buff が要るか」の切り上げ計算。

```
例: datalen=56 → send=64
(64 + 511) / 512 = 575 / 512 = 1   (1 個の sk_buff)

例: datalen=520 → send=528
(528 + 511) / 512 = 1039 / 512 = 2  (2 個の sk_buff)
```

### ステップ③ `× (IPV4_HEADER_SIZE + 240)` — 1 sk_buff あたりのオーバーヘッド

```
IPV4_HEADER_SIZE = 20   (IP ヘッダ固定長)
240                      (sk_buff 内部オーバーヘッドの見積もり)
─────────────────────────
合計 260 バイト/sk_buff
```

iputils のコメント（ping.c:1030）：
> "Estimate memory eaten by single packet. It is rough estimate.  
>  Actually, for small datalen's it depends on kernel side a lot."

（1パケットが食うメモリの**粗い見積もり**。実際は datalen が小さいとカーネル側の影響が大きい）

### 計算例（デフォルト datalen=56）

```
send = 56 + 8 = 64
     + ((64 + 511) / 512) * 260
     = 64 + 1 * 260
     = 324 バイト
```

つまり「1パケット送るのに約 324 バイトのカーネルメモリが要る」という見積もり。

---

## 4. SO_SNDBUF の設定

```c
int sndbuf = config->sndbuf ? config->sndbuf : (int)send;
setsockopt(fd, SOL_SOCKET, SO_SNDBUF, &sndbuf, sizeof(sndbuf));
```

| 条件 | 値 | 意味 |
|------|----|------|
| `-S` オプションなし（`sndbuf==0`） | `send`（324 バイト）| 1パケット分だけ確保 |
| `-S 65536` 等で指定あり | その値 | ユーザー指定を優先 |

通常の ping（`-l 1` デフォルト）は 1 パケットずつ送るため 1 パケット分で十分。

---

## 5. preload と SO_RCVBUF の関係

`-l <preload>` は「返信を待たずに一気に送るパケット数」。

```
preload=1（デフォルト）: [送信] → [受信待ち] → [送信] → ...  （1往復ずつ）
preload=3:               [送信][送信][送信] → [受信][受信][受信]  （3発同時）
```

preload が大きいほど、同時に空中を飛ぶパケットが増える。  
受信キューはその**全パケット分**を溜め込める必要がある：

```c
int hold;
if ((int)send > INT_MAX / config->preload) {
    // preload が大きすぎて hold がオーバーフローする場合
    error(0, "WARNING: buffer size overflow, reduce packet size or preload\n");
    hold = INT_MAX;   // 最大値で設定してとりあえず続行
} else {
    hold = (int)send * config->preload;   // ← 1パケット分 × 同時飛行数
}
```

```
例: send=324, preload=3
hold = 324 * 3 = 972 バイト → SO_RCVBUF に設定
```

---

## 6. hold と rcvbuf の使い分け

```c
int rcvbuf = hold;    // ← 「欲しいサイズ」を記憶
if (hold < 65536)
    hold = 65536;     // ← 最低 64KB は確保（Linux カーネルの推奨最小値）

setsockopt(fd, SOL_SOCKET, SO_RCVBUF, &hold, sizeof(hold));

socklen_t tmplen = sizeof(hold);
if (getsockopt(fd, SOL_SOCKET, SO_RCVBUF, &hold, &tmplen) == 0) {
    if (hold < rcvbuf)   // ← カーネルが実際に確保した量 < 欲しかった量
        error(0, "WARNING: probably, rcvbuf is not enough to hold preload\n");
}
```

| 変数 | 意味 |
|------|------|
| `rcvbuf` | preload 分を受け取るために**欲しいサイズ** |
| `hold` | `setsockopt` に渡す値（`max(rcvbuf, 65536)`）、その後 `getsockopt` の結果で上書き |

`getsockopt` で読み直す理由：カーネルには `/proc/sys/net/core/rmem_max` による上限がある。  
`setsockopt` で 1MB を要求してもカーネルが 256KB に丸めることがある。  
その場合「preload 分を溜めきれない可能性がある」と警告する。

---

## 7. 全体のデータフロー図

```
ping_init() 呼び出し時
│
├─ config->datalen = 56（デフォルト）
├─ config->sndbuf  = 0 （-S 未指定）
└─ config->preload = 1 （-l 未指定）
           │
           ▼
set_socket_buff(fd, config)
           │
           ├─ send = 64 + 260 = 324   ← 1パケットのカーネルメモリ見積もり
           │
           ├─ SO_SNDBUF = 324          ← 送信キュー（1パケット分）
           │
           ├─ hold = 324 * 1 = 324
           │   → max(324, 65536) = 65536
           ├─ SO_RCVBUF = 65536        ← 受信キュー（最低 64KB）
           │
           └─ getsockopt で確認
               カーネルが 65536 以上確保 → OK
               カーネルが 324 未満     → WARNING
```

---

## 8. まとめ

| 疑問 | 答え |
|------|------|
| iputils のどこ？ | `ping_common.c:443` の `sock_setbufs()`、`ping.c:1034` で呼ばれる |
| なぜバッファサイズを計算する？ | カーネルデフォルトは小さすぎる場合があるため、パケットサイズに応じて適切に設定する |
| `datalen + 8` の 8 は？ | ICMP ヘッダの固定長 |
| `(x+511)/512 * 260` は？ | sk_buff 単位での粗いメモリ見積もり（iputils のコメントも「rough estimate」と明記） |
| preload で rcvbuf を掛ける理由 | 同時に空中を飛ぶパケット数分の受信バッファが必要 |
| `getsockopt` で確認する理由 | カーネルが rmem_max で切り詰める可能性があるため |
