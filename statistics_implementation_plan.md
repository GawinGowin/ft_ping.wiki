# ft_ping統計機能実装計画書

## 概要

本文書は、iputils pingの`gather_statistics`関数を参考に、ft_pingプロジェクトに統計処理機能を実装するための詳細な計画書です。

## 1. 現状分析

### 1.1 既存の統計フィールド

`t_ping_master`構造体には以下の統計フィールドが既に定義されています：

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

### 1.2 不足している機能

- 重複パケット検出システム（ビットマップベース）
- RTT統計計算ロジック
- 最終統計計算・表示機能
- パケット解析における統計収集

## 2. 実装対象機能

### 2.1 重複検出システム

iputils pingと同等のビットマップベース重複検出システムを実装します。

#### 2.1.1 データ構造

```c
#define MAX_DUP_CHK 0x10000  // 65536個のシーケンス番号を追跡
#define BITMAP_SHIFT 6       // 64bit単位でのビット操作用

typedef uint64_t bitmap_t;

struct rcvd_table {
    bitmap_t bitmap[MAX_DUP_CHK / (sizeof(bitmap_t) * 8)];
};
```

#### 2.1.2 ビット操作マクロ

```c
#define A(bit) (rts->rcvd_tbl.bitmap[(bit) >> BITMAP_SHIFT])
#define B(bit) (((bitmap_t)1) << ((bit) & ((1 << BITMAP_SHIFT) - 1)))
```

#### 2.1.3 ヘルパー関数

```c
// 受信済みパケットの記録
static inline void rcvd_set(struct ping_master *master, uint16_t seq);

// 重複チェック（戻り値: 0=新規, 非0=重複）
static inline bitmap_t rcvd_test(struct ping_master *master, uint16_t seq);
```

### 2.2 RTT統計計算

#### 2.2.1 RTT計算アルゴリズム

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

#### 2.2.2 統計収集関数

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

### 2.3 最終統計計算・表示

#### 2.3.1 統計計算アルゴリズム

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

#### 2.3.2 表示フォーマット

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

### 2.4 パケット解析の強化

#### 2.4.1 parse_reply関数の完全実装

```c
/**
 * @brief 受信したICMPパケットを解析し統計情報を更新
 * 
 * @param master ping処理のマスター構造体
 * @param packet 受信パケットデータ
 * @param packet_len パケット長
 * @param from 送信元アドレス
 * @param recv_time 受信時刻
 * @return 解析結果（0: 成功, 負数: エラー）
 */
static int parse_reply(
    t_ping_master *master,
    void *packet,
    size_t packet_len,
    struct sockaddr_in *from,
    struct timeval *recv_time);
```

#### 2.4.2 実装内容

1. **IPヘッダーの解析**（RAWソケットの場合）
2. **ICMPヘッダーの検証**
   - タイプ・コードの確認
   - チェックサムの検証
   - 識別子の照合
3. **タイムスタンプの抽出と RTT計算**
4. **重複検出の実行**
5. **統計情報の更新**

## 3. 実装計画

### 3.1 Phase 1: データ構造の拡張

- [ ] `ft_ping.h`に重複検出用構造体を追加
- [ ] `t_ping_master`構造体に`rcvd_table`フィールドを追加
- [ ] ビット操作マクロの定義

### 3.2 Phase 2: 重複検出システムの実装

- [ ] `rcvd_set()`関数の実装
- [ ] `rcvd_test()`関数の実装
- [ ] 初期化処理の追加

### 3.3 Phase 3: 統計計算機能の実装

- [ ] `gather_statistics_usecase()`関数の実装
- [ ] RTT計算ロジックの実装
- [ ] 指数加重移動平均の計算

### 3.4 Phase 4: パケット解析の強化

- [ ] `parse_reply()`関数の完全実装
- [ ] ICMPパケット解析ロジック
- [ ] タイムスタンプ処理の実装

### 3.5 Phase 5: 表示機能の実装

- [ ] `finish_statistics_usecase()`関数の実装
- [ ] 最終統計計算の実装
- [ ] フォーマット出力の実装

### 3.6 Phase 6: 統合とテスト

- [ ] 既存コードとの統合
- [ ] `receive_replies_usecase()`の更新
- [ ] `main_loop()`の統計表示部分の更新
- [ ] 動作テストとデバッグ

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

### 5.2 統合テスト

- [ ] 実際のネットワーク環境でのテスト
- [ ] 大量パケット送信時の動作テスト
- [ ] エラー状況での動作テスト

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

## 7. 参考資料

- iputils ping実装（ping_common.c, ping.h）
- RFC 792 (Internet Control Message Protocol)
- 統計学における分散・標準偏差の計算方法