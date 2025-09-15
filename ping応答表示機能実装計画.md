# ping応答表示機能実装計画

## 概要

現在のft_pingには、ICMPエコー要求の送信機能は実装されていますが、エコー応答の受信・解析・表示機能が未実装です。本ドキュメントでは、標準的なpingコマンドと同等の応答表示機能を実装するための詳細な計画を示します。

## 現在の実装状況

### 実装済み機能
- ICMPエコー要求パケットの作成と送信
- 基本的なソケット管理
- メインループの骨格
- シグナルハンドリング

### 未実装機能
- **ICMPエコー応答の受信・解析**
- **パケット内容の検証**
- **RTT（往復時間）の計算**
- **応答パケットの標準的な表示**

## 標準的なping出力フォーマット

```
64 bytes from 8.8.8.8: icmp_seq=1 ttl=64 time=4.17 ms
64 bytes from 8.8.8.8: icmp_seq=2 ttl=64 time=3.92 ms
```

### 出力要素の詳細
- **パケットサイズ**: 受信したバイト数
- **送信元IP**: 応答元のIPアドレス
- **シーケンス番号**: `icmp_seq=N`
- **TTL値**: `ttl=N`
- **RTT時間**: `time=X.XX ms`

## 実装すべき機能

### 1. ICMPパケット受信機能の強化（msghdr構造体使用）

#### 現在の`receive_replies_usecase`関数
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

#### 改善方針：msghdr構造体の導入
ADR-001に基づき、ping応答解析にmsghdr構造体を導入し、必要な情報を取得する：

1. **msghdr構造体による詳細情報取得**
2. **受信時刻の正確な記録**
3. **送信元IP・TTL値の取得**
4. **補助データ（ancillary data）の活用**

### 2. ICMPパケット解析機能

#### 必要な検証項目
- **ICMPタイプ**: ICMP_ECHOREPLY (0) かどうか
- **ID確認**: 自分が送信したパケットかどうか
- **シーケンス番号**: 正しい順序かどうか
- **チェックサム**: パケットの整合性

#### 抽出すべき情報
- **送信元IPアドレス**
- **シーケンス番号**
- **タイムスタンプ**（RTT計算用）
- **TTL値**

### 3. RTT計算機能

#### 計算方法
```c
// 送信時にパケットに埋め込まれたタイムスタンプを抽出
struct timeval *send_time = (struct timeval *)&icmp->timestamp;

// 受信時刻との差分を計算
double rtt_ms = (recv_time.tv_sec - send_time->tv_sec) * 1000.0 +
                (recv_time.tv_usec - send_time->tv_usec) / 1000.0;
```

### 4. 出力表示機能

#### 基本的な出力フォーマット
```c
printf("%d bytes from %s: icmp_seq=%d time=%.2f ms\n", 
       packet_size, inet_ntoa(from_addr), seq, rtt_ms);
```

#### TTL値の取得と表示
IPヘッダーからTTL値を抽出するか、recvmsgの補助データから取得

## 実装アプローチ

### Phase 1: 基本的な受信・表示機能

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

### Phase 2: 詳細機能の追加

1. **TTL値の表示**
2. **重複パケットの検出**
3. **エラーパケットの適切な処理**

## 実装詳細

### 設計方針
**ADR-001の決定事項**に従い、以下の方針で実装する：
- **受信処理のみ**msghdr構造体を導入
- **既存の独自ICMP構造体**（`t_icmp`）は維持
- **送信処理**は現状のまま維持（将来のISSUE-001で対応）

### 1. msghdr構造体の設定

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

### 2. ICMPパケットの検証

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

### 3. 統計情報の管理

```c
typedef struct {
    unsigned long tmin;    // 最小RTT
    unsigned long tmax;    // 最大RTT
    unsigned long tsum;    // RTT合計
    unsigned long tsum2;   // RTT二乗合計
    int nrepeats;          // 重複パケット数
    int nchecksum;         // チェックサムエラー数
} t_ping_stats;
```

## テスト計画

### 単体テスト
- ICMPパケット解析機能
- RTT計算機能
- 出力フォーマット機能

### 統合テスト
- 実際のネットワーク環境でのpingテスト
- 様々なターゲット（localhost, 外部サーバー）でのテスト

## 期待される結果

実装完了後、以下のような出力が得られることを目標とします：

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

## 実装の優先順位

1. **高優先度**: 基本的な受信・解析・表示機能（msghdr構造体使用）
2. **中優先度**: TTL値の表示、統計情報の表示
3. **低優先度**: 重複検出、詳細なエラーハンドリング

## 将来の改善計画

この実装は段階的改善の第一歩として位置付けられます：

### 現在のPhase: ping応答表示機能
- msghdr構造体による受信処理の実装
- 基本的な出力表示機能

### 将来のPhase（詳細は[将来の改善課題.md](./将来の改善課題.md)参照）
- **ISSUE-001**: パケット管理の統一化（送信処理もmsghdr構造体に）
- **ISSUE-002**: ICMP構造体の標準化検討
- **ISSUE-003**: エラーハンドリングの強化

## 関連ドキュメント

- [アーキテクチャ意思決定記録.md](./アーキテクチャ意思決定記録.md) - 設計判断の根拠
- [将来の改善課題.md](./将来の改善課題.md) - 長期的な改善計画

この計画に従って段階的に実装することで、確実に動作するping応答表示機能を実現し、将来的な拡張への基盤を構築します。