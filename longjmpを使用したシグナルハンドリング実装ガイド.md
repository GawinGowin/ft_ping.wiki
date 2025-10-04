# longjmpによるCtrl+Cハンドリング実装方法

## 概要

`longjmp`と`setjmp`を使用することで、シグナルハンドラから直接メインループを抜けることができます。現在のft_pingの実装では、グローバル変数`g_is_exiting`を使用してシグナルの状態を管理していますが、longjmpを使用することで、より直接的で効率的なシグナルハンドリングが可能になります。

## 現在のft_pingのシグナルハンドリング

現在の実装（ft_ping.c:11-21）:
```c
volatile int g_is_exiting = 0;

static void signal_handler(int signo) {
  if (signo == SIGINT) {
    g_is_exiting = 1;
  }
}
```

この方法では、メインループで`g_is_exiting`を定期的にチェックする必要があります。

## longjmpを使用したシグナルハンドリング

### 1. 基本的な実装方法

```c
#include <setjmp.h>
#include <signal.h>

static jmp_buf sigint_jmp_buf;
static volatile sig_atomic_t sigint_received = 0;

static void sigint_handler(int signo) {
    if (signo == SIGINT) {
        sigint_received = 1;
        longjmp(sigint_jmp_buf, 1);
    }
}

int main() {
    if (setjmp(sigint_jmp_buf) != 0) {
        // SIGINTを受信してlongjmpで戻ってきた場合
        printf("\\nCtrl+C received. Exiting...\\n");
        cleanup_and_exit();
        return 0;
    }
    
    // シグナルハンドラを設定
    signal(SIGINT, sigint_handler);
    
    // メインループ
    while (1) {
        // ping処理
        // g_is_exitingのチェックが不要
    }
}
```

### 2. ft_pingへの適用例

```c
// ft_ping.h に追加
#include <setjmp.h>
extern jmp_buf g_sigint_jmp_buf;
extern volatile sig_atomic_t g_sigint_received;

// ft_ping.c の修正
static jmp_buf g_sigint_jmp_buf;
static volatile sig_atomic_t g_sigint_received = 0;

static void signal_handler(int signo) {
    if (signo == SIGINT) {
        g_sigint_received = 1;
        longjmp(g_sigint_jmp_buf, 1);
    }
}

int entrypoint(int argc, char **argv) {
    t_ping_master master;
    
    // setjmpでジャンプポイントを設定
    if (setjmp(g_sigint_jmp_buf) != 0) {
        // SIGINTを受信した場合の処理
        printf("\\n--- %s ping statistics ---\\n", master.hostname);
        show_statistics(&master);
        cleanup_usecase(0, &master);
        return 0;
    }
    
    configure_state(&master);
    // ... 初期化処理
    
    signal(SIGINT, signal_handler);
    
    // メインループ（g_is_exitingのチェックが不要）
    main_loop(&master, packet, packet_size);
    
    return 0;
}
```

### 3. main_loopの簡略化

```c
static void main_loop(t_ping_master *master, void *packet_ptr, size_t packet_size) {
    void *recved_packet = malloc(packet_size);
    if (!recved_packet) {
        error(1, "malloc failed\\n");
    }
    
    // 無限ループ（longjmpで抜ける）
    while (1) {
        int next = pinger(master, packet_ptr, packet_size);
        next = schedule_exit(master, next);
        
        if (next <= 0) continue;
        
        // polling処理
        // ... 受信処理
        
        receive_replies_usecase(master, recved_packet, packet_size, &polling, &recv_error);
    }
    
    free(recved_packet);
}
```

## 利点と注意点

### 利点
1. **直接的な制御**: シグナル受信時に即座にメインループを抜けることができる
2. **コードの簡略化**: `g_is_exiting`のチェックが不要になる
3. **効率性**: ポーリングによるオーバーヘッドを削減

### 注意点
1. **リソースの解放**: longjmpで飛ぶ前に、適切なクリーンアップが必要
2. **スレッドセーフティ**: マルチスレッド環境では注意が必要
3. **ネストしたsetjmp**: 複数のsetjmpが存在する場合の管理が複雑

## 実装時の考慮事項

### 1. クリーンアップ処理

```c
static void cleanup_before_exit(t_ping_master *master) {
    if (master->sockfd != -1) {
        close(master->sockfd);
    }
    // その他のリソース解放
}

static void signal_handler(int signo) {
    if (signo == SIGINT) {
        // 最小限のクリーンアップ
        g_sigint_received = 1;
        longjmp(g_sigint_jmp_buf, 1);
    }
}
```

### 2. 統計情報の表示

```c
if (setjmp(g_sigint_jmp_buf) != 0) {
    // SIGINTを受信した場合
    printf("\\n--- %s ping statistics ---\\n", master.hostname);
    printf("%d packets transmitted, %d received, %d%% packet loss\\n",
           master.ntransmitted, master.nreceived, 
           (master.ntransmitted - master.nreceived) * 100 / master.ntransmitted);
    cleanup_usecase(0, &master);
    return 0;
}
```

### 3. 他のシグナルとの統合

```c
static void signal_handler(int signo) {
    switch (signo) {
        case SIGINT:
            g_sigint_received = 1;
            longjmp(g_sigint_jmp_buf, SIGINT);
            break;
        case SIGALRM:
            g_sigalrm_received = 1;
            longjmp(g_sigint_jmp_buf, SIGALRM);
            break;
        default:
            break;
    }
}
```

## iputils pingの実装例

実際のiputils pingでは、longjmpを使用した高度なシグナルハンドリングが実装されています。

### 構造体の定義

```c
/* ping.h:188-189 */
struct ping_rts {
    volatile int in_pr_addr;    /* pr_addr() is executing */
    jmp_buf pr_addr_jmp;
    // ... other fields
};
```

### シグナルハンドラの実装

```c
/* ping_common.c:244-249 */
static void sigexit(int signo __attribute__((__unused__)))
{
    global_rts->exiting = 1;
    if (global_rts->in_pr_addr)
        longjmp(global_rts->pr_addr_jmp, 0);
}
```

### セットアップ

```c
/* ping_common.c:553-555 */
set_signal(SIGINT, sigexit);
set_signal(SIGALRM, sigexit);
set_signal(SIGQUIT, sigstatus);
```

### 使用例

```c
/* 特定の処理の前にsetjmpを設定 */
if (setjmp(global_rts->pr_addr_jmp) != 0) {
    /* シグナルを受信してlongjmpで戻ってきた場合 */
    return;
}

global_rts->in_pr_addr = 1;
/* 長時間実行される処理（例：DNS解決、アドレス表示など） */
global_rts->in_pr_addr = 0;
```

### iputils実装の特徴

1. **状態管理**: `in_pr_addr`フラグで特定の処理中かどうかを管理
2. **条件付きlongjmp**: 特定の処理中のみlongjmpを実行
3. **グローバルな状態**: `global_rts`を使用してグローバルな状態を管理
4. **複数シグナル対応**: SIGINT、SIGALRM、SIGQUITを統一的に処理

### ft_pingへの応用

iputils pingの実装を参考に、ft_pingでも同様のアプローチを採用できます：

```c
/* ft_ping.h に追加 */
typedef struct ping_master {
    // ... existing fields
    volatile int in_critical_section;
    jmp_buf critical_section_jmp;
} t_ping_master;

/* ft_ping.c の修正 */
static void signal_handler(int signo) {
    if (signo == SIGINT) {
        g_is_exiting = 1;
        if (global_master && global_master->in_critical_section) {
            longjmp(global_master->critical_section_jmp, 1);
        }
    }
}

/* DNS解決やその他の長時間処理でのlongjmp使用 */
void dns_lookup_with_interrupt(const char *hostname, struct sockaddr_in *addr) {
    if (setjmp(global_master->critical_section_jmp) != 0) {
        /* 中断された場合のクリーンアップ */
        return;
    }
    
    global_master->in_critical_section = 1;
    /* DNS解決処理 */
    dns_lookup(hostname, addr);
    global_master->in_critical_section = 0;
}
```

## まとめ

longjmpを使用することで、より直接的で効率的なシグナルハンドリングが可能になります。iputils pingの実装例では、状態管理と条件付きlongjmpを組み合わせることで、安全で効率的なシグナルハンドリングを実現しています。

ft_pingでも同様のアプローチを採用することで、より堅牢なシグナルハンドリングが可能になります。ただし、適切なクリーンアップ処理とリソース管理に注意を払う必要があります。実装の際は、段階的に実装し、十分なテストを行うことが重要です。