# Ping出力メッセージの実装詳細

このドキュメントは、iputils pingプログラムにおける
```
64 bytes from localhost (::1): icmp_seq=1 ttl=64 time=0.052 ms
```
のような出力メッセージの実装について説明します。

## 概要

ping応答の出力は主に`ping/ping_common.c`の`gather_statistics`関数によって生成されます。この関数は、受信したICMPパケットを処理し、統計情報を更新し、ユーザー向けの出力を生成します。

## 実装構造

### 1. メイン処理関数

**ファイル**: `ping/ping_common.c:747`
**関数**: `gather_statistics`

```c
int gather_statistics(struct ping_rts *rts, uint8_t *icmph, int icmplen,
                     int cc, uint16_t seq, int hops,
                     int csfailed, struct timeval *tv, char *from,
                     void (*pr_reply)(uint8_t *icmph, int cc), int multicast,
                     int wrong_source)
```

#### 引数の詳細説明

| 引数 | 型 | 説明 |
|------|-----|------|
| `rts` | `struct ping_rts *` | ping実行時のランタイム状態構造体へのポインタ。統計情報、設定、各種カウンタを保持 |
| `icmph` | `uint8_t *` | 受信したICMPヘッダへのポインタ |
| `icmplen` | `int` | ICMPヘッダのサイズ(バイト単位) |
| `cc` | `int` | 受信したパケット全体のサイズ(バイト単位) |
| `seq` | `uint16_t` | ICMPパケットのシーケンス番号 |
| `hops` | `int` | TTL(Time To Live)の値。0以上の場合に出力に表示される |
| `csfailed` | `int` | チェックサム失敗フラグ。1の場合は受信カウントをデクリメントし、チェックサム失敗カウント(`nchecksum`)をインクリメント |
| `tv` | `struct timeval *` | 受信時刻。RTT(往復時間)計算に使用される |
| `from` | `char *` | 送信元アドレスの文字列表現(出力表示用) |
| `pr_reply` | `void (*)(uint8_t *, int)` | ICMP応答の詳細を出力するコールバック関数。NULLでない場合に呼び出される |
| `multicast` | `int` | マルチキャストパケットかどうかのフラグ。重複パケット表示の制御に使用 |
| `wrong_source` | `int` | 送信元アドレスが期待と異なる場合のフラグ。1の場合「(DIFFERENT ADDRESS!)」を出力 |

#### 関数の主な処理内容

1. **受信カウント更新**: `rts->nreceived`をインクリメント
2. **シーケンス番号の確認**: チェックサム成功時に`acknowledge(rts, seq)`を呼び出し
3. **RTT計算**: タイミング情報がある場合、往復時間を計算し統計を更新
4. **重複検出**: `rcvd_test()`で重複パケットを検出し、`dupflag`を設定
5. **チェックサム失敗処理**: `csfailed`が1の場合、`nchecksum`をインクリメントし、`nreceived`をデクリメント
6. **出力生成**: quietモードでない場合、詳細な応答情報を出力
7. **データ検証**: 受信データと送信データを比較し、不一致があれば報告

### 2. 出力フォーマットの構成要素

ping応答メッセージは以下の順序で構築されます：

#### 2.1 タイムスタンプ（オプション）
**場所**: `ping_common.c:834`
```c
print_timestamp(rts);
```

**表示条件**: `-D`オプションが指定されている場合のみ表示されます。
- **オプション**: `-D` (print timestamps)
- **実装**: `ping_common.c:295-303`の`print_timestamp`関数
- **フォーマット**: `[秒.マイクロ秒] ` (例: `[1609459200.123456] `)
- **制御フラグ**: `rts->opt_ptimeofday`が1の場合に有効

#### 2.2 バイト数とホスト名
**場所**: `ping_common.c:835`
```c
printf(_("%d bytes from %s:"), cc, from);
```
- `cc`: 受信したパケットのサイズ（バイト）
- `from`: 送信元ホスト名またはIPアドレス

#### 2.3 ICMPシーケンス番号
**場所**: `ping_common.c:837-838` → `ping.c:1630` (IPv4) / `ping6_common.c:677` (IPv6)
```c
if (pr_reply)
    pr_reply(icmph, cc);
```

IPv4の場合（`ping.c:1630`）:
```c
printf(_(" icmp_seq=%u"), ntohs(icp->un.echo.sequence));
```

IPv6の場合（`ping6_common.c:677`）:
```c
printf(_(" icmp_seq=%u"), ntohs(icmph->icmp6_seq));
```

#### 2.4 識別子（詳細モード）
**場所**: `ping_common.c:840-841`
```c
if (rts->opt_verbose && rts->ident != -1)
    printf(_(" ident=%d"), ntohs(rts->ident));
```

**表示条件**: 以下の2つの条件が両方満たされた場合のみ表示されます。
- **条件1**: `-v`オプション（詳細モード）が指定されている (`rts->opt_verbose == 1`)
- **条件2**: 識別子が設定されている (`rts->ident != -1`)

**識別子の設定方法**:
- **自動設定**: RAWソケット使用時は`getpid() & 0xFFFF`で自動設定 (`ping_common.c:560-561`)
- **手動設定**: `-e <identifier>`オプションで明示的に指定 (`ping.c:407-409`)
- **初期値**: `-1` (未設定状態) (`ping.c:343`)
- **フォーマット**: ` ident=識別子` (例: ` ident=12345`)

#### 2.5 TTL値
**場所**: `ping_common.c:843-844`
```c
if (hops >= 0)
    printf(_(" ttl=%d"), hops);
```

#### 2.6 応答時間
**場所**: `ping_common.c:850-877`

時間表示の精度は応答時間によって動的に調整されます：

```c
if (rts->timing) {
    char *fmt;
    char fmt2[30];
    long int num, dec = 0;

    if (rts->opt_rtt_precision) {
        // 高精度モード: 常に3桁小数点
        fmt = "%ld.%03ld";
        num = triptime / 1000;
        dec = triptime % 1000;
    } else if (triptime >= 100000 - 50) {
        // 100ms以上: 整数表示
        fmt = "%ld";
        num = (triptime + 500) / 1000;
    } else if (triptime >= 10000 - 5) {
        // 10-100ms: 1桁小数点
        fmt = "%ld.%01ld";
        num = (triptime + 50) / 1000;
        dec = ((triptime + 50) % 1000) / 100;
    } else if (triptime >= 1000) {
        // 1-10ms: 2桁小数点
        fmt = "%ld.%02ld";
        num = (triptime + 5) / 1000;
        dec = ((triptime + 5) % 1000) / 10;
    } else {
        // 1ms未満: 3桁小数点
        fmt = "%ld.%03ld";
        num = triptime / 1000;
        dec = triptime % 1000;
    }
    snprintf(fmt2, sizeof(fmt2), _(" time=%s ms"), fmt);
    printf(fmt2, num, dec);
}
```

#### 2.7 エラーフラグ
**場所**: `ping_common.c:879-884`

```c
if (dupflag && (!multicast || rts->opt_verbose))
    printf(_(" (DUP!)"));
if (csfailed)
    printf(_(" (BAD CHECKSUM!)"));
if (wrong_source)
    printf(_(" (DIFFERENT ADDRESS!)"));
```

## RTT（Round Trip Time）計算

### 時間計算の処理フロー

1. **受信時刻取得**: 受信したパケットから送信時のタイムスタンプを取得
2. **時間差計算**: `tvsub(tv, &tmp_tv)` で現在時刻から送信時刻を引く
3. **妥当性チェック**: 異常な時間値の検出と修正
4. **マイクロ秒単位変換**: `triptime = tv->tv_sec * 1000000 + tv->tv_usec`
5. **統計更新**: min/max/avg/rttの更新

### 精度調整ロジック

時間表示は応答時間の大きさに応じて自動的に精度が調整されます：

- **100ms以上**: 整数表示（例: `123 ms`）
- **10-100ms**: 1桁小数点（例: `12.3 ms`）
- **1-10ms**: 2桁小数点（例: `1.23 ms`）
- **1ms未満**: 3桁小数点（例: `0.123 ms`）

## 特別なモード

### フラッドモード (`-f`オプション)
**場所**: `ping_common.c:825-829`
```c
if (rts->opt_flood) {
    if (!csfailed)
        write_stdout("\b \b", 3);  // バックスペース + スペース + バックスペース
    else
        write_stdout("\bC", 2);    // バックスペース + 'C'（チェックサム エラー）
}
```

### 静粛モード (`-q`オプション)
**場所**: `ping_common.c:822-823`
```c
if (rts->opt_quiet)
    return 1;  // 通常の出力をスキップ
```

## データ検証

**場所**: `ping_common.c:886-901`

受信パケットのデータ部分を送信時のデータと比較し、不一致があれば詳細な情報を出力します。

## Reply送信元検証ロジック

### 概要

iputils/pingでは、受信したICMP echo replyが期待する送信元から返答されたものかを判断するため、2段階の検証を行います。

### 1. ICMP ID検証: `is_ours()` 関数

**ファイル**: `ping/ping_common.c:1016-1019`

```c
inline int is_ours(struct ping_rts *rts, socket_st *sock, uint16_t id)
{
    return sock->socktype == SOCK_DGRAM || id == rts->ident;
}
```

**目的**: 受信したICMPパケットがこのpingプロセス宛てかを判定

**動作**:
- **DGRAMソケット**: カーネルがフィルタリングするため常に`true`を返す
- **RAWソケット**: ICMP echo IDがプロセスID (`rts->ident`) と一致するか確認

### 2. 送信元アドレス検証: `ping4_parse_reply()`

**ファイル**: `ping/ping.c:1686-1692`

```c
if (icp->type == ICMP_ECHOREPLY) {
    // ステップ1: ICMP IDが自プロセスのものか確認
    if (!is_ours(rts, sock, icp->un.echo.id))
        return 1;  // 自分宛てではない

    // ステップ2: 送信元アドレスが送信先と一致するか確認
    if (!rts->broadcast_pings && !rts->multicast &&
        from->sin_addr.s_addr != rts->whereto.sin_addr.s_addr)
        wrong_source = 1;  // 送信元が期待するアドレスと異なる

    if (gather_statistics(rts, (uint8_t *)icp, sizeof(*icp), cc,
                          ntohs(icp->un.echo.sequence),
                          reply_ttl, csfailed, tv, pr_addr(rts, from, sizeof *from),
                          pr_echo_reply, rts->multicast, wrong_source)) {
        fflush(stdout);
        return 0;
    }
}
```

### 検証手順の詳細

#### ステップ1: ID検証
- `is_ours()`を使用してICMP echo IDを検証
- 一致しない場合は`return 1`で処理を中断（パケットを無視）

#### ステップ2: 送信元アドレス検証
- **検証条件**: ブロードキャストおよびマルチキャストではない場合のみ
- **比較対象**:
  - `from->sin_addr.s_addr`: 受信パケットの送信元アドレス
  - `rts->whereto.sin_addr.s_addr`: 送信時の宛先アドレス
- **結果**: 一致しない場合は`wrong_source = 1`を設定

#### wrong_sourceフラグの使用

**ファイル**: `ping/ping_common.c:883-884`

```c
if (wrong_source)
    printf(_(" (DIFFERENT ADDRESS!)"));
```

- `wrong_source`フラグが立っている場合、出力メッセージに`(DIFFERENT ADDRESS!)`が追加される
- パケット自体は処理されるが、ユーザーに警告を表示

### IPv6の場合の検証

**ファイル**: `ping/ping6_common.c:860-866`

```c
if (icmph->icmp6_type == ICMP6_ECHO_REPLY) {
    if (!is_ours(rts, sock, icmph->icmp6_id))
        return 1;

    if (!rts->multicast && !rts->subnet_router_anycast &&
        memcmp(&from->sin6_addr.s6_addr, &rts->whereto6.sin6_addr.s6_addr, 16))
        wrong_source = 1;  // IPv6では16バイトのmemcmp
    /* ... */
}
```

- IPv6では128ビット（16バイト）のアドレスを`memcmp()`で比較

### エラーパケットの検証

**ファイル**: `ping/ping.c:1720-1723`

ICMP error messages（DEST_UNREACH、TIME_EXCEEDEDなど）の場合:

```c
if (icp1->type != ICMP_ECHO ||
    iph->daddr != rts->whereto.sin_addr.s_addr ||  // 埋め込まれたIPヘッダの宛先確認
    !is_ours(rts, sock, icp1->un.echo.id))
    return 1;
```

- エラーパケットに含まれる元のIPヘッダの宛先アドレスも検証

### 主要データ構造

**ファイル**: `ping/ping.h:156-215`

```c
struct ping_rts {
    int ident;                      // プロセスIDでパケット識別
    struct sockaddr_in whereto;     // ping送信先（IPv4）
    struct sockaddr_in6 whereto6;   // ping送信先（IPv6）
    int broadcast_pings;            // ブロードキャストフラグ
    int multicast;                  // マルチキャストフラグ
    /* ... */
};
```

### ft_pingでの実装ポイント

1. **受信時**: `recvmsg()`の`msg.msg_name`に送信元アドレスが格納される
2. **比較**: `from->sin_addr.s_addr`と`master->whereto.sin_addr.s_addr`を比較
3. **処理**: 一致しない場合は警告を表示するか、パケットを無視

```c
struct sockaddr_in *from = (struct sockaddr_in *)msg.msg_name;

if (from->sin_addr.s_addr != master->whereto.sin_addr.s_addr) {
    // 期待と異なる送信元
    printf(" (DIFFERENT ADDRESS!)");
}
```

## まとめ

ping出力は単一の関数で統合的に処理されており、多様なオプションと状況に応じて適切なフォーマットで情報を表示します。時間表示の動的精度調整や、エラー検出機能など、実用的な実装が行われています。