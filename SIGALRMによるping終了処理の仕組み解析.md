# SIGALRMによるping終了処理の仕組み解析

## 概要

本ドキュメントでは、iputils pingコマンドにおけるSIGALRMシグナルを用いた終了処理メカニズムについて詳細に解析し、その実装方法と動作原理を記録する。

## 分析対象コード

- **参照実装**: `/reference/iputils/ping/`
- **主要ファイル**: `ping_common.c`, `ping.h`
- **分析対象関数**: `__schedule_exit()`, `sigexit()`, `set_signal()`

## SIGALRMハンドラーの設定

### 1. シグナルハンドラーの登録

**ファイル**: `ping_common.c:554`
```c
set_signal(SIGALRM, sigexit);
```

この設定は`setup()`関数内で以下の他のシグナルと同時に設定される：
- `SIGINT` → `sigexit` ハンドラー（Ctrl+C割り込み）
- `SIGALRM` → `sigexit` ハンドラー（タイマー満了）
- `SIGQUIT` → `sigstatus` ハンドラー（ステータス表示）

### 2. set_signal関数の実装

**ファイル**: `ping.h:332-341`
```c
static inline void set_signal(int signo, void (*handler)(int))
{
    struct sigaction sa;
    
    memset(&sa, 0, sizeof(sa));
    
    sa.sa_handler = (void (*)(int))handler;
    sa.sa_flags = SA_RESTART;
    sigaction(signo, &sa, NULL);
}
```

**特徴**:
- `sigaction()`を使用した現代的なシグナル処理
- `SA_RESTART`フラグによるシステムコールの自動再開
- 安全で予測可能なシグナルハンドリング

## SIGALRMハンドラーの実装

### sigexit関数

**ファイル**: `ping_common.c:244-249`
```c
static void sigexit(int signo __attribute__((__unused__)))
{
    global_rts->exiting = 1;
    if (global_rts->in_pr_addr)
        longjmp(global_rts->pr_addr_jmp, 0);
}
```

### 処理内容詳細

1. **グレースフル終了の準備**
   - `global_rts->exiting = 1`により終了フラグを設定
   - メインループに終了処理を委任する方式

2. **名前解決処理の安全な中断**
   - `global_rts->in_pr_addr`：DNS解決等の処理中フラグ
   - `longjmp()`による処理の即座中断と安全な復帰

## タイマー設定メカニズム

### __schedule_exit関数による動的タイマー設定

**ファイル**: `ping_common.c:256-280`

```c
int __schedule_exit(int next)
{
    static unsigned long waittime;
    struct itimerval it;
    
    if (waittime)
        return next;
    
    // 待機時間の計算
    if (global_rts->nreceived) {
        waittime = 2 * global_rts->tmax;  // 最大RTTの2倍
        if (waittime < 1000 * (unsigned long)global_rts->interval)
            waittime = 1000 * global_rts->interval;
    } else {
        waittime = global_rts->lingertime * 1000;  // デフォルト待機時間
    }
    
    // タイマー設定
    it.it_interval.tv_sec = 0;
    it.it_interval.tv_usec = 0;
    it.it_value.tv_sec = waittime / 1000000;
    it.it_value.tv_usec = waittime % 1000000;
    setitimer(ITIMER_REAL, &it, NULL);
    return next;
}
```

### 待機時間決定ロジック

1. **応答パケットありの場合**
   - 基本待機時間 = `2 × 最大RTT`
   - 最小保証時間 = `1000 × ping間隔`
   - より長い方を採用

2. **応答パケットなしの場合**
   - 待機時間 = `lingertime × 1000`（マイクロ秒単位）

## __schedule_exit()の呼び出し条件

### メインループ内での呼び出しタイミング

**ファイル**: `ping_common.c:582-735` (`main_loop`関数内)
```c
for (;;) {
    // 終了条件チェック
    if (rts->exiting) break;
    if (rts->npackets && rts->nreceived + rts->nerrors >= rts->npackets) break;
    if (rts->deadline && rts->nerrors) break;
    
    // パケット送信ループ
    do {
        next = pinger(rts, fset, sock);    // パケット送信
        next = schedule_exit(rts, next);   // ←ここで呼び出し判定
    } while (next <= 0);
    
    // パケット受信処理...
}
```

### schedule_exit関数による条件判定

**ファイル**: `ping.h:345-350`
```c
static inline int schedule_exit(struct ping_rts *rts, int next)
{
    if (rts->npackets && rts->ntransmitted >= rts->npackets && !rts->deadline)
        next = __schedule_exit(next);
    return next;
}
```

### 呼び出し条件の詳細

`__schedule_exit()`が実行される条件：

1. **パケット数制限が設定されている** (`rts->npackets > 0`)
   - `-c N`オプションでパケット数Nが指定されている

2. **指定数のパケット送信が完了** (`rts->ntransmitted >= rts->npackets`)
   - 送信済みパケット数が指定数以上に達している

3. **デッドラインが設定されていない** (`!rts->deadline`)
   - `-w`オプション（実行時間制限）が指定されていない

### 実行制御メカニズム

```c
int __schedule_exit(int next)
{
    static unsigned long waittime;  // 静的変数による一度だけ実行制御
    
    if (waittime)  // 既に実行済みの場合はそのまま返す
        return next;
    
    // 以下、初回実行時のみ処理される
    // ...待機時間計算とタイマー設定...
}
```

### 呼び出しシーケンス

1. **毎回のパケット送信後**: `pinger()`関数実行直後
2. **条件チェック**: `schedule_exit()`で3つの条件を確認
3. **初回実行**: 条件満たした初回のみ`__schedule_exit()`実行
4. **タイマー設定**: SIGALRMタイマーを設定して将来の終了をスケジュール
5. **以降の呼び出し**: 静的変数により早期return

### 動作例

```bash
# 5個のパケット送信後、応答待ちタイマーを設定
ping -c 5 example.com

# デッドライン付きの場合、__schedule_exitは呼ばれない
ping -c 5 -w 10 example.com
```

このメカニズムにより、指定されたパケット数の送信完了後も、最後の応答パケットを受信する十分な時間を確保できる。

## deadline機能による強制終了

### プログラム実行期限の設定

**ファイル**: `ping_common.c:562-570`
```c
if (rts->deadline) {
    struct itimerval it;
    
    it.it_interval.tv_sec = 0;
    it.it_interval.tv_usec = 0;
    it.it_value.tv_sec = rts->deadline;
    it.it_value.tv_usec = 0;
    setitimer(ITIMER_REAL, &it, NULL);
}
```

## 設計上の特徴と利点

### 1. 二重のタイマー制御
- **deadline**: プログラム全体の実行時間制限
- **schedule_exit**: パケット送信完了後の適応的な待機

### 2. 適応的な待機時間
- ネットワーク状況（RTT）に応じた動的調整
- 応答の有無による待機戦略の切り替え

### 3. 安全な非同期処理
- `longjmp/setjmp`による例外的制御フローの管理
- DNS解決等の長時間処理の安全な中断

### 4. グレースフル終了
- 即座終了ではなく、メインループによる適切な後処理
- リソースリークの防止

## 実装における注意点

### setjmp/longjmpの使用
- DNS解決処理中のタイムアウト処理に限定使用
- スタック巻き戻しによる安全な処理中断
- `global_rts->pr_addr_jmp`によるジャンプ先管理

### シグナル安全性
- ハンドラー内では最小限の処理のみ実行
- 複雑な処理は`exiting`フラグ経由でメインループに委任

## 技術的知見

1. **ITIMER_REALの選択理由**
   - 実時間（wall clock time）ベースの確実なタイムアウト
   - プロセス状態に依存しない動作保証

2. **SA_RESTARTフラグの効果**
   - システムコール中断時の自動再開
   - アプリケーションレベルでのエラーハンドリング簡略化

3. **静的変数によるタイマー重複防止**
   - `__schedule_exit`内の`static unsigned long waittime`
   - 複数回呼び出し時の重複タイマー設定防止

## まとめ

iputils pingの終了処理は、以下の要素を組み合わせた堅牢な設計となっている：

- **適応的タイマー**: ネットワーク状況に応じた動的な待機時間調整
- **安全な中断処理**: longjmp/setjmpによる処理中断メカニズム
- **グレースフル終了**: シグナルハンドラーによる協調的な終了処理
- **二重の時間制限**: deadlineと適応的待機による多層的な制御

この実装パターンは、ネットワークプログラムにおけるタイムアウト処理の参考実装として有用である。

---
**作成日**: 2025-06-22  
**分析対象**: iputils ping (reference/iputils/ping/)  
**分析者**: Claude Code Analysis