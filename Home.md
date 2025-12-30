# ft_ping 機能実装計画書

## 概要

本ドキュメントは、ft_pingプロジェクトにおける主要機能の実装計画を包括的にまとめたものです。ping応答表示機能、統計処理機能、出力メッセージ機能の3つの主要機能について、iputils pingの実装を参考にした詳細な実装計画を提示します。

## 1. ping応答表示機能の実装計画

### 1.1 現在の実装状況

**実装済み機能**:
- ICMPエコー要求パケットの作成と送信
- 基本的なソケット管理
- メインループの骨格
- シグナルハンドリング

**未実装機能**:
- **ICMPエコー応答の受信・解析**
- **パケット内容の検証**
- **RTT（往復時間）の計算**
- **応答パケットの標準的な表示**

### 1.2 標準的なping出力フォーマット

```
64 bytes from 8.8.8.8: icmp_seq=1 ttl=64 time=4.17 ms
64 bytes from 8.8.8.8: icmp_seq=2 ttl=64 time=3.92 ms
```

**出力要素の詳細**:
- **パケットサイズ**: 受信したバイト数
- **送信元IP**: 応答元のIPアドレス
- **シーケンス番号**: `icmp_seq=N`
- **TTL値**: `ttl=N`
- **RTT時間**: `time=X.XX ms`

### 1.3 実装すべき機能

#### ICMPパケット受信機能の強化（msghdr構造体使用）

**現在の`receive_replies_usecase`関数**:
```c
// 現在の実装（usecases.c:258-279）
int receive_replies_usecase(
    t_ping_master *master, void *packet_buffer, size_t packlen,
    int *polling, int *recv_error) {
    // スタブ実装のみ
    ret = recvmsg(master->sockfd, packet_buffer, *polling);
    master->nreceived++;
    return (0);
}
```

**改善方針：msghdr構造体の導入**
ADR-001に基づき、ping応答解析にmsghdr構造体を導入し、必要な情報を取得:

1. **msghdr構造体による詳細情報取得**
2. **受信時刻の正確な記録**
3. **送信元IP・TTL値の取得**
4. **補助データ（ancillary data）の活用**

#### ICMPパケット解析機能

**必要な検証項目**:
- **ICMPタイプ**: ICMP_ECHOREPLY (0) かどうか
- **ID確認**: 自分が送信したパケットかどうか
- **シーケンス番号**: 正しい順序かどうか
- **チェックサム**: パケットの整合性

**抽出すべき情報**:
- **送信元IPアドレス**
- **シーケンス番号**
- **タイムスタンプ**（RTT計算用）
- **TTL値**

#### RTT計算機能

**計算方法**:
```c
// 送信時にパケットに埋め込まれたタイムスタンプを抽出
struct timeval *send_time = (struct timeval *)&icmp->timestamp;

// 受信時刻との差分を計算
double rtt_ms = (recv_time.tv_sec - send_time->tv_sec) * 1000.0 +
                (recv_time.tv_usec - send_time->tv_usec) / 1000.0;
```

#### 出力表示機能

**基本的な出力フォーマット**:
```c
printf("%d bytes from %s: icmp_seq=%d time=%.2f ms\n",
       packet_size, inet_ntoa(from_addr), seq, rtt_ms);
```

**TTL値の取得と表示**:
IPヘッダーからTTL値を抽出するか、recvmsgの補助データから取得

### 1.4 実装アプローチ

#### Phase 1: 基本的な受信・表示機能

1. **`receive_replies_usecase`関数の強化**
   - msghdr構造体の適切な設定
   - 受信時刻の記録
   - 基本的なパケット検証

2. **`parse_icmp_reply`関数の新規実装**
   - ICMPヘッダーの解析
   - 基本的な検証
   - RTT計算

3. **基本的な出力表示**
   - パケットサイズ、送信元IP、シーケンス番号、RTTの表示

#### Phase 2: 詳細機能の追加

1. **TTL値の表示**
2. **重複パケットの検出**
3. **エラーパケットの適切な処理**

### 1.5 実装詳細

**設計方針**（ADR-001の決定事項に従う）:
- **受信処理のみ**msghdr構造体を導入
- **既存の独自ICMP構造体**（`t_icmp`）は維持
- **送信処理**は現状のまま維持（将来のISSUE-001で対応）

**msghdr構造体の設定**:
```c
struct msghdr msg;
struct iovec iov;
struct sockaddr_in from_addr;
char control_buf[256];

memset(&msg, 0, sizeof(msg));
msg.msg_name = &from_addr;           // 送信元IP取得用
msg.msg_namelen = sizeof(from_addr);
msg.msg_iov = &iov;
msg.msg_iovlen = 1;
msg.msg_control = control_buf;       // TTL、タイムスタンプ取得用
msg.msg_controllen = sizeof(control_buf);

iov.iov_base = packet_buffer;
iov.iov_len = packlen;
```

**ICMPパケットの検証**:
```c
int validate_icmp_reply(t_icmp *icmp, size_t packet_size, uint16_t expected_id) {
    // タイプ検証
    if (icmp->type != ICMP_ECHOREPLY) {
        return -1;
    }

    // ID検証
    if (ntohs(icmp->id) != expected_id) {
        return -1;
    }

    // チェックサム検証
    uint16_t orig_checksum = icmp->checksum;
    icmp->checksum = 0;
    uint16_t calculated_checksum = calculate_checksum(icmp, packet_size);
    icmp->checksum = orig_checksum;

    if (orig_checksum != calculated_checksum) {
        return -1;
    }

    return 0;
}
```

### 1.6 期待される結果

実装完了後、以下のような出力が得られることを目標とします:

```bash
$ ./ft_ping google.com
PING google.com (142.250.191.78) 56(84) bytes of data.
64 bytes from 142.250.191.78: icmp_seq=1 ttl=117 time=4.17 ms
64 bytes from 142.250.191.78: icmp_seq=2 ttl=117 time=3.92 ms
64 bytes from 142.250.191.78: icmp_seq=3 ttl=117 time=4.05 ms
^C
--- google.com ping statistics ---
3 packets transmitted, 3 received, 0% packet loss
round-trip min/avg/max = 3.920/4.047/4.170 ms
```

## 2. 統計機能実装計画

### 2.1 現状分析

**既存の統計フィールド**（`t_ping_master`構造体）:

```c
/* 基本カウンタ */
int ntransmitted;    // 送信パケット数
int nreceived;       // 受信パケット数
long nrepeats;       // 重複パケット数
long nchecksum;      // チェックサム不正パケット数
long nerrors;        // エラーパケット数

/* RTT統計 */
long tmin;           // 最小RTT（マイクロ秒、初期値: LONG_MAX）
long tmax;           // 最大RTT（マイクロ秒、初期値: 0）
double tsum;         // RTT合計値（平均計算用、初期値: 0.0）
double tsum2;        // RTT二乗和（標準偏差計算用、初期値: 0.0）
uint64_t rtt;        // 指数加重移動平均RTT（固定小数点、8倍スケール、初期値: 0）
int pipesize;        // 同時送信中のパケット数（最大値、初期値: 0）
```

**不足している機能**:
- 重複パケット検出システム（ビットマップベース）
- RTT統計計算ロジック
- 最終統計計算・表示機能
- パケット解析における統計収集

### 2.2 実装対象機能

#### 重複検出システム

iputils pingと同等のビットマップベース重複検出システムを実装します。

**データ構造**:
```c
#define MAX_DUP_CHK 0x10000  // 65536個のシーケンス番号を追跡
#define BITMAP_SHIFT 6       // 64bit単位でのビット操作用

typedef uint64_t bitmap_t;

struct rcvd_table {
    bitmap_t bitmap[MAX_DUP_CHK / (sizeof(bitmap_t) * 8)];
};
```

**ビット操作マクロ**:
```c
#define A(bit) (rts->rcvd_tbl.bitmap[(bit) >> BITMAP_SHIFT])
#define B(bit) (((bitmap_t)1) << ((bit) & ((1 << BITMAP_SHIFT) - 1)))
```

**ヘルパー関数**:
```c
// 受信済みパケットの記録
static inline void rcvd_set(struct ping_master *master, uint16_t seq);

// 重複チェック（戻り値: 0=新規, 非0=重複）
static inline bitmap_t rcvd_test(struct ping_master *master, uint16_t seq);
```

#### RTT統計計算

**RTT計算アルゴリズム**:
```c
// 1. タイムスタンプの取得と差分計算
struct timeval recv_time, send_time;
gettimeofday(&recv_time, NULL);
memcpy(&send_time, packet_data, sizeof(send_time));

// 2. RTT計算（マイクロ秒単位）
long triptime = (recv_time.tv_sec - send_time.tv_sec) * 1000000 +
                (recv_time.tv_usec - send_time.tv_usec);

// 3. 統計値の更新
master->tsum += triptime;
master->tsum2 += (double)((long long)triptime * (long long)triptime);
if (triptime < master->tmin) master->tmin = triptime;
if (triptime > master->tmax) master->tmax = triptime;

// 4. 指数加重移動平均（EWMA）の計算
if (!master->rtt)
    master->rtt = ((uint64_t)triptime) * 8;
else
    master->rtt += triptime - master->rtt / 8;
```

**統計収集関数**:
```c
/**
 * @brief ICMP応答パケットの統計情報を収集・更新
 *
 * @param master ping処理のマスター構造体
 * @param seq パケットのシーケンス番号
 * @param triptime RTT（マイクロ秒単位）
 * @param is_duplicate 重複パケットかどうかのフラグ
 */
void gather_statistics_usecase(
    t_ping_master *master,
    uint16_t seq,
    long triptime,
    int is_duplicate);
```

#### 最終統計計算・表示

**統計計算アルゴリズム**:
```c
// パケット損失率の計算
double loss_percentage = ((master->ntransmitted - master->nreceived) * 100.0) /
                         master->ntransmitted;

// 平均RTTの計算
long total_received = master->nreceived + master->nrepeats;
long avg_rtt = master->tsum / total_received;

// 分散の計算（オーバーフロー対策）
long long variance;
if (master->tsum < INT_MAX) {
    variance = (master->tsum2 - ((master->tsum * master->tsum) / total_received)) /
               total_received;
} else {
    variance = (master->tsum2 / total_received) - (avg_rtt * avg_rtt);
}

// 標準偏差の計算
double std_dev = sqrt(variance);
```

**表示フォーマット**:
```c
// パケット統計の表示
printf("--- %s ping statistics ---\n", master->hostname);
printf("%d packets transmitted, %d received",
       master->ntransmitted, master->nreceived);

if (master->nrepeats)
    printf(", +%ld duplicates", master->nrepeats);
if (master->nchecksum)
    printf(", +%ld corrupted", master->nchecksum);
if (master->nerrors)
    printf(", +%ld errors", master->nerrors);

printf(", %.1f%% packet loss\n", loss_percentage);

// RTT統計の表示
if (master->nreceived && master->timing) {
    printf("rtt min/avg/max/mdev = %.3f/%.3f/%.3f/%.3f ms\n",
           master->tmin / 1000.0,
           avg_rtt / 1000.0,
           master->tmax / 1000.0,
           std_dev / 1000.0);
}
```

### 2.3 実装計画

#### Phase 1: データ構造の拡張
- [ ] `ft_ping.h`に重複検出用構造体を追加
- [ ] `t_ping_master`構造体に`rcvd_table`フィールドを追加
- [ ] ビット操作マクロの定義

#### Phase 2: 重複検出システムの実装
- [ ] `rcvd_set()`関数の実装
- [ ] `rcvd_test()`関数の実装
- [ ] 初期化処理の追加

#### Phase 3: 統計計算機能の実装
- [ ] `gather_statistics_usecase()`関数の実装
- [ ] RTT計算ロジックの実装
- [ ] 指数加重移動平均の計算

#### Phase 4: 表示機能の実装
- [ ] `finish_statistics_usecase()`関数の実装
- [ ] 最終統計計算の実装
- [ ] フォーマット出力の実装

#### Phase 5: 統合とテスト
- [ ] 既存コードとの統合
- [ ] `receive_replies_usecase()`の更新
- [ ] `main_loop()`の統計表示部分の更新
- [ ] 動作テストとデバッグ

## 3. ping応答メッセージの出力実装詳細

### 3.1 概要

iputils pingプログラムにおける以下のような出力メッセージの実装について説明します:
```
64 bytes from localhost (::1): icmp_seq=1 ttl=64 time=0.052 ms
```

ping応答の出力は主に`ping/ping_common.c`の`gather_statistics`関数によって生成されます。

### 3.2 メイン処理関数

**ファイル**: `ping/ping_common.c:747`
**関数**: `gather_statistics`

```c
int gather_statistics(struct ping_rts *rts, uint8_t *icmph, int icmplen,
                     int cc, uint16_t seq, int hops,
                     int csfailed, struct timeval *tv, char *from,
                     void (*pr_reply)(uint8_t *icmph, int cc), int multicast,
                     int wrong_source)
```

**引数の詳細説明**:

| 引数 | 型 | 説明 |
|------|-----|------|
| `rts` | `struct ping_rts *` | ping実行時のランタイム状態構造体へのポインタ |
| `icmph` | `uint8_t *` | 受信したICMPヘッダへのポインタ |
| `icmplen` | `int` | ICMPヘッダのサイズ(バイト単位) |
| `cc` | `int` | 受信したパケット全体のサイズ(バイト単位) |
| `seq` | `uint16_t` | ICMPパケットのシーケンス番号 |
| `hops` | `int` | TTL(Time To Live)の値 |
| `csfailed` | `int` | チェックサム失敗フラグ |
| `tv` | `struct timeval *` | 受信時刻（RTT計算に使用） |
| `from` | `char *` | 送信元アドレスの文字列表現 |
| `pr_reply` | `void (*)(uint8_t *, int)` | ICMP応答詳細出力コールバック |
| `multicast` | `int` | マルチキャストパケットフラグ |
| `wrong_source` | `int` | 送信元アドレス不一致フラグ |

**関数の主な処理内容**:
1. **受信カウント更新**: `rts->nreceived`をインクリメント
2. **シーケンス番号の確認**: チェックサム成功時に`acknowledge(rts, seq)`を呼び出し
3. **RTT計算**: タイミング情報がある場合、往復時間を計算し統計を更新
4. **重複検出**: `rcvd_test()`で重複パケットを検出し、`dupflag`を設定
5. **チェックサム失敗処理**: `csfailed`が1の場合、`nchecksum`をインクリメント
6. **出力生成**: quietモードでない場合、詳細な応答情報を出力
7. **データ検証**: 受信データと送信データを比較し、不一致があれば報告

### 3.3 出力フォーマットの構成要素

ping応答メッセージは以下の順序で構築されます:

#### タイムスタンプ（オプション）
**場所**: `ping_common.c:834`
```c
print_timestamp(rts);
```

**表示条件**: `-D`オプションが指定されている場合のみ
- **フォーマット**: `[秒.マイクロ秒] ` (例: `[1609459200.123456] `)
- **制御フラグ**: `rts->opt_ptimeofday`が1の場合に有効

#### バイト数とホスト名
**場所**: `ping_common.c:835`
```c
printf(_("%d bytes from %s:"), cc, from);
```

#### ICMPシーケンス番号
**場所**: `ping_common.c:837-838` → `ping.c:1630` (IPv4) / `ping6_common.c:677` (IPv6)

IPv4の場合:
```c
printf(_(" icmp_seq=%u"), ntohs(icp->un.echo.sequence));
```

IPv6の場合:
```c
printf(_(" icmp_seq=%u"), ntohs(icmph->icmp6_seq));
```

#### 識別子（詳細モード）
**場所**: `ping_common.c:840-841`
```c
if (rts->opt_verbose && rts->ident != -1)
    printf(_(" ident=%d"), ntohs(rts->ident));
```

**表示条件**:
- `-v`オプション（詳細モード）が指定されている
- 識別子が設定されている (`rts->ident != -1`)

#### TTL値
**場所**: `ping_common.c:843-844`
```c
if (hops >= 0)
    printf(_(" ttl=%d"), hops);
```

#### 応答時間
**場所**: `ping_common.c:850-877`

時間表示の精度は応答時間によって動的に調整されます:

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

#### エラーフラグ
**場所**: `ping_common.c:879-884`

```c
if (dupflag && (!multicast || rts->opt_verbose))
    printf(_(" (DUP!)"));
if (csfailed)
    printf(_(" (BAD CHECKSUM!)"));
if (wrong_source)
    printf(_(" (DIFFERENT ADDRESS!)"));
```

### 3.4 RTT（Round Trip Time）計算

**時間計算の処理フロー**:
1. **受信時刻取得**: 受信したパケットから送信時のタイムスタンプを取得
2. **時間差計算**: `tvsub(tv, &tmp_tv)` で現在時刻から送信時刻を引く
3. **妥当性チェック**: 異常な時間値の検出と修正
4. **マイクロ秒単位変換**: `triptime = tv->tv_sec * 1000000 + tv->tv_usec`
5. **統計更新**: min/max/avg/rttの更新

**精度調整ロジック**:
- **100ms以上**: 整数表示（例: `123 ms`）
- **10-100ms**: 1桁小数点（例: `12.3 ms`）
- **1-10ms**: 2桁小数点（例: `1.23 ms`）
- **1ms未満**: 3桁小数点（例: `0.123 ms`）

## 4. 修正対象ファイル

### 4.1 `cmd/ft_ping/ft_ping.h`
- 重複検出用データ構造の追加
- 新しい関数プロトタイプの追加
- ビット操作マクロの定義

### 4.2 `cmd/ft_ping/usecases.c`
- `gather_statistics_usecase()`関数の実装
- `finish_statistics_usecase()`関数の実装
- `parse_reply()`関数の完全実装
- 重複検出ヘルパー関数の実装

### 4.3 `cmd/ft_ping/ft_ping.c`
- `main_loop()`の統計表示部分の更新
- 初期化処理の更新

## 5. テスト計画

### 5.1 単体テスト
- [ ] 重複検出機能のテスト
- [ ] RTT計算の精度テスト
- [ ] 統計計算の正確性テスト
- [ ] ICMPパケット解析機能
- [ ] 出力フォーマット機能

### 5.2 統合テスト
- [ ] 実際のネットワーク環境でのテスト
- [ ] 大量パケット送信時の動作テスト
- [ ] エラー状況での動作テスト
- [ ] 様々なターゲット（localhost, 外部サーバー）でのテスト

### 5.3 比較テスト
- [ ] iputils pingとの出力比較
- [ ] 統計値の精度比較

## 6. 注意事項

### 6.1 パフォーマンス
- ビットマップ操作は高速だが、メモリ使用量に注意
- RTT計算でのオーバーフロー対策
- 浮動小数点演算の精度に注意

### 6.2 互換性
- iputils pingとの出力フォーマット互換性
- 異なるプラットフォームでの動作確認

### 6.3 エラーハンドリング
- 不正なパケットの適切な処理
- メモリ不足時の動作
- 統計計算でのゼロ除算対策

## 7. 実装の優先順位

### 高優先度
1. 基本的な受信・解析・表示機能（msghdr構造体使用）
2. RTT計算とシンプルな統計表示

### 中優先度
1. TTL値の表示
2. 統計情報の詳細表示
3. 重複パケット検出

### 低優先度
1. 詳細なエラーハンドリング
2. 精密な時間表示精度調整

## 参考資料

- [アーキテクチャ意思決定記録.md](./アーキテクチャ意思決定記録.md) - 設計判断の根拠
- [将来の改善課題.md](./将来の改善課題.md) - 長期的な改善計画
- iputils ping実装（ping_common.c, ping.h）
- RFC 792 (Internet Control Message Protocol)
- 統計学における分散・標準偏差の計算方法
