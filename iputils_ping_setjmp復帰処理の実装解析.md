# iputils pingにおけるsetjmpからの復帰処理解説

## 概要

iputils pingでは、DNS解決処理中にシグナル（SIGINT/SIGALRM）を受信した場合、`setjmp`/`longjmp`を使用して安全に処理を中断し、通常の終了処理に移行します。

## 関連コードの構造

### 1. シグナルハンドラの設定

```c
/* ping_common.c:553-555 */
set_signal(SIGINT, sigexit);
set_signal(SIGALRM, sigexit);
set_signal(SIGQUIT, sigstatus);
```

### 2. シグナルハンドラの実装

```c
/* ping_common.c:244-249 */
static void sigexit(int signo __attribute__((__unused__)))
{
    global_rts->exiting = 1;
    if (global_rts->in_pr_addr)
        longjmp(global_rts->pr_addr_jmp, 0);
}
```

## setjmpによる復帰ポイントの設定

### pr_addr関数での実装

```c
char *_pr_addr(struct ping_rts *rts, void *sa, socklen_t salen, int resolve_name)
{
    static char buffer[4096] = "";
    static struct sockaddr_storage last_sa = {0};
    static socklen_t last_salen = 0;
    char name[NI_MAXHOST] = "";
    char address[NI_MAXHOST] = "";

    if (salen == last_salen && !memcmp(sa, &last_sa, salen))
        return buffer;

    memcpy(&last_sa, sa, (last_salen = salen));

    // ★ここがsetjmpによる復帰ポイント
    rts->in_pr_addr = !setjmp(rts->pr_addr_jmp);

    getnameinfo(sa, salen, address, sizeof address, NULL, 0, getnameinfo_flags | NI_NUMERICHOST);
    if (!rts->exiting && resolve_name && (rts->opt_force_lookup || !rts->opt_numeric))
        getnameinfo(sa, salen, name, sizeof name, NULL, 0, getnameinfo_flags);

    if (*name && strncmp(name, address, NI_MAXHOST))
        snprintf(buffer, sizeof buffer, "%s (%s)", name, address);
    else
        snprintf(buffer, sizeof buffer, "%s", address);

    rts->in_pr_addr = 0;

    return (buffer);
}
```

## setjmpからの復帰処理の詳細

### 1. setjmpの動作メカニズム

```c
rts->in_pr_addr = !setjmp(rts->pr_addr_jmp);
```

- **初回実行時**: `setjmp`は0を返す → `!0 = 1` → `in_pr_addr = 1`
- **longjmp復帰時**: `setjmp`は非0を返す → `!非0 = 0` → `in_pr_addr = 0`

### 2. 処理の流れ

#### 通常の処理フロー

1. **setjmpを実行**: `in_pr_addr = 1`に設定
2. **DNS解決開始**: `getnameinfo`でIPアドレスを数値文字列に変換
3. **逆引き実行**: 必要に応じて`getnameinfo`でホスト名を取得
4. **結果の整形**: buffer に結果を格納
5. **フラグクリア**: `in_pr_addr = 0`に設定
6. **復帰**: bufferを返却

#### シグナル受信時の処理フロー

1. **DNS解決中にシグナル受信**: `in_pr_addr = 1`の状態
2. **sigexit実行**: `exiting = 1`、`longjmp`実行
3. **setjmp地点に復帰**: `in_pr_addr = 0`に設定される
4. **DNS解決をスキップ**: `exiting`フラグにより処理を短縮
5. **安全な終了処理**: 部分的な結果でbufferを構築

### 3. longjmp復帰後の具体的な動作

```c
// longjmp復帰後、この時点でin_pr_addr = 0
rts->in_pr_addr = !setjmp(rts->pr_addr_jmp);  // 0が設定される

// IPアドレスの数値表示（基本的に安全・高速）
getnameinfo(sa, salen, address, sizeof address, NULL, 0, getnameinfo_flags | NI_NUMERICHOST);

// ★ここで短縮処理が発生
if (!rts->exiting && resolve_name && (rts->opt_force_lookup || !rts->opt_numeric))
    getnameinfo(sa, salen, name, sizeof name, NULL, 0, getnameinfo_flags);
    // rts->exiting = 1なので、この時間のかかる逆引き処理はスキップされる

// アドレスのみで結果を構築
if (*name && strncmp(name, address, NI_MAXHOST))
    snprintf(buffer, sizeof buffer, "%s (%s)", name, address);
else
    snprintf(buffer, sizeof buffer, "%s", address);  // ★基本的にこちらが実行される

rts->in_pr_addr = 0;  // 念のためクリア

return (buffer);  // IPアドレスのみの文字列を返却
```

## 実装の利点

### 1. 安全性の確保

- **リソースリーク防止**: DNS解決中のメモリやファイルディスクリプタの適切な解放
- **状態の一貫性**: 部分的な処理結果によるバッファオーバーフローの防止
- **デッドロック回避**: ネットワーク待機中の永続的なハングアップを防止

### 2. ユーザビリティの向上

- **即座の応答**: Ctrl+Cによる即座の中断
- **部分的な結果表示**: 可能な限りの情報（IPアドレス）を表示
- **統計情報の保持**: 既に収集された統計情報は保持

### 3. 堅牢性の向上

- **ネットワーク障害への対応**: DNS解決に失敗した場合の回復
- **タイムアウト処理**: 長時間の DNS 解決に対する適切な処理
- **メモリ効率**: 静的バッファの再利用による効率的なメモリ使用

## 実際の使用例

### 1. 正常な DNS 解決

```bash
$ ping google.com
PING google.com (142.250.196.14) 56(84) bytes of data.
```

結果: `google.com (142.250.196.14)`

### 2. DNS解決中の中断

```bash
$ ping slow-dns-server.com
PING slow-dns-server.com (192.168.1.1) 56(84) bytes of data.
^C  # DNS解決中にCtrl+Cを押下
```

結果: `192.168.1.1` (IPアドレスのみ表示)

### 3. DNS解決失敗時の処理

```bash
$ ping 8.8.8.8
PING 8.8.8.8 (8.8.8.8) 56(84) bytes of data.
```

結果: `8.8.8.8` (逆引き失敗時もIPアドレスを表示)

## ft_pingでの応用可能性

### 1. 現状の課題

- SIGQUITが無視される設定
- DNS解決中の中断処理が未実装
- 長時間のDNS解決でハングアップする可能性

### 2. 改善案

```c
/* ft_ping.h に追加 */
typedef struct ping_master {
    // ... 既存フィールド
    volatile int in_dns_lookup;
    jmp_buf dns_lookup_jmp;
    volatile int exiting;
} t_ping_master;

/* DNS解決での setjmp/longjmp 使用例 */
char *safe_dns_lookup(const char *hostname, struct sockaddr_in *addr) {
    static char buffer[256];
    
    if (setjmp(global_master->dns_lookup_jmp) != 0) {
        // シグナルで中断された場合
        snprintf(buffer, sizeof(buffer), "%s", hostname);
        return buffer;
    }
    
    global_master->in_dns_lookup = 1;
    
    // DNS解決処理
    struct hostent *host = gethostbyname(hostname);
    if (host) {
        snprintf(buffer, sizeof(buffer), "%s (%s)", hostname, 
                inet_ntoa(*(struct in_addr*)host->h_addr));
    } else {
        snprintf(buffer, sizeof(buffer), "%s", hostname);
    }
    
    global_master->in_dns_lookup = 0;
    return buffer;
}
```

### 3. シグナルハンドラの改善

```c
static void signal_handler(int signo) {
    if (signo == SIGINT) {
        global_master->exiting = 1;
        if (global_master->in_dns_lookup) {
            longjmp(global_master->dns_lookup_jmp, 1);
        }
    }
}
```

## まとめ

iputils pingの`setjmp`/`longjmp`実装は、DNS解決などの時間のかかる処理を安全に中断し、ユーザーに即座の応答を提供する優れた設計です。ft_pingでも同様の仕組みを実装することで、より堅牢で使いやすいpingコマンドを実現できます。

重要なポイント：
1. **復帰ポイントの明確化**: `setjmp`の位置と復帰後の処理フローの設計
2. **状態管理**: `in_pr_addr`フラグによる適切な状態管理
3. **部分的な結果の活用**: 可能な限りの情報をユーザーに提供
4. **リソースの適切な管理**: 中断時のメモリリークやファイルディスクリプタの管理