# iputils/ping における RAW ソケットと DGRAM ソケットの実装解析

このドキュメントでは、`reference/iputils/ping` における RAW ソケットと DGRAM ソケットの実装について詳細に解析し、ft_ping プロジェクトとの比較を行います。

## 概要

iputils/ping は、ICMPパケットの送受信に2種類のソケットタイプを動的に選択できる仕組みを持っています：

1. **DGRAM ソケット** (`SOCK_DGRAM`) - カーネルによる非特権ICMP送信
2. **RAW ソケット** (`SOCK_RAW`) - 特権が必要なraw ICMP送信

## ソケット選択ロジック

### 選択の流れ

`reference/iputils/ping/ping.c:create_socket()` 関数において、以下の順序でソケット作成を試行します：

```c
static void create_socket(struct ping_rts *rts, socket_st *sock, int family,
          int socktype, int protocol, int requisite)
{
    int do_fallback = 0;

    // 1. まず DGRAM ソケットを試行
    if (socktype == SOCK_DGRAM)
        sock->fd = socket(family, socktype, protocol);

    // 2. DGRAM が失敗した場合のフォールバック判定
    if (sock->fd == -1 && errno == EAFNOSUPPORT && family == AF_INET)
        do_fallback = 1;
    if (sock->fd == -1 && errno == EPROTONOSUPPORT)
        do_fallback = 1;
    if (sock->fd == -1 && errno == EACCES)
        do_fallback = 1;

    // 3. RAW ソケットにフォールバック
    if (socktype == SOCK_RAW || do_fallback) {
        socktype = SOCK_RAW;
        sock->fd = socket(family, SOCK_RAW, protocol);
    }

    sock->socktype = socktype;
}
```

### フォールバック条件

DGRAM から RAW ソケットへのフォールバックが発生する場合：

1. **EAFNOSUPPORT** - カーネルがping socketをサポートしていない
2. **EPROTONOSUPPORT** - プロトコルがサポートされていない
3. **EACCES** - ユーザーがping socketの使用を許可されていない

## パケット構築の違い

### DGRAM ソケット（非特権）

**構造体:** `struct icmphdr` のみを使用
```c
// poc/icmp/icmp_dgram_example.c から
struct icmphdr *icmp_header = (struct icmphdr *)packet_buffer;
icmp_header->type = ICMP_ECHO;
icmp_header->code = 0;
icmp_header->checksum = 0;
icmp_header->un.echo.id = htons(getpid());
icmp_header->un.echo.sequence = htons(1);
```

**特徴:**
- IPヘッダはカーネルが自動生成
- ICMPヘッダ + ペイロードのみを送信
- 非特権ユーザーでも実行可能
- チェックサムはカーネルが計算（ただし、手動計算も可能）

### RAW ソケット（特権必要）

**構造体:** `struct ip_icmp` (IPヘッダ + ICMPヘッダ)
```c
// poc/icmp/icmp_raw_example.c から
struct ip_icmp {
    struct iphdr ip;
    struct icmphdr icmp;
};

// IPヘッダの手動設定が必要
packet->ip.version = 4;
packet->ip.ihl = 5;
packet->ip.tot_len = htons(packet_size);
packet->ip.protocol = IPPROTO_ICMP;
```

**特徴:**
- IPヘッダを手動で構築する必要がある
- `IP_HDRINCL` オプションでIPヘッダを含めることを指定
- root権限または `CAP_NET_RAW` capability が必要
- 完全なパケット制御が可能

## iputils/ping での送信実装

### ping4_send_probe 関数の実装

`reference/iputils/ping/ping.c:ping4_send_probe()` 関数では、ソケットタイプに関係なく同じ関数を使用していますが、内部的にはソケットタイプによって異なる処理が行われます：

```c
int ping4_send_probe(struct ping_rts *rts, socket_st *sock, void *packet,
             unsigned packet_size)
{
    struct icmphdr *icp;
    int cc;

    icp = (struct icmphdr *)packet;
    icp->type = ICMP_ECHO;
    icp->code = 0;
    icp->checksum = 0;
    icp->un.echo.sequence = htons(rts->ntransmitted + 1);
    icp->un.echo.id = rts->ident;

    // タイミング情報の設定
    if (rts->timing) {
        // タイムスタンプをペイロードに埋め込み
    }

    cc = rts->datalen + 8; // ICMPヘッダ(8) + データ

    // チェックサム計算
    icp->checksum = in_cksum((unsigned short *)icp, cc, 0);

    // 送信
    i = sendto(sock->fd, icp, cc, 0,
               (struct sockaddr *)&rts->whereto, sizeof(rts->whereto));

    return (cc == i ? 0 : i);
}
```

### 統一インターフェース

iputils/ping は `socket_st` 構造体を使用してソケットタイプを抽象化しています：

```c
typedef struct socket_st {
    int fd;        // ソケットファイルディスクリプタ
    int socktype;  // SOCK_RAW または SOCK_DGRAM
} socket_st;
```

## 権限とCapability

### 権限チェック機能

iputils/ping には詳細な権限管理機能があります：

```c
#ifdef HAVE_LIBCAP
static inline int enable_capability_raw(void)  { return modify_capability(CAP_NET_RAW,   CAP_SET);   }
static inline int disable_capability_raw(void) { return modify_capability(CAP_NET_RAW,   CAP_CLEAR); }
#endif

// エラーメッセージでの権限に関する案内
if (socktype == SOCK_RAW && geteuid() != 0)
    error(0, 0, _("=> missing cap_net_raw+p capability or setuid?"));
```

## ft_ping プロジェクトとの比較

### 現在の ft_ping 実装

ft_ping は現在、以下のような単純な実装になっています：
- RAW ソケットのみを使用（`cmd/ft_ping/infra.c`）
- フォールバック機能なし
- 権限チェック機能は基本的

### 推奨改善点

1. **動的ソケット選択の実装**
   - DGRAM ソケットを優先的に試行
   - 失敗時のRAW ソケットフォールバック機能

2. **エラーハンドリングの改善**
   - 適切なエラーメッセージと権限に関する案内
   - Capability ベースの権限管理

3. **統一インターフェース**
   - `socket_st` のような抽象化構造体の導入
   - ソケットタイプに依存しない送信関数

## 実装例

### 改良されたソケット作成関数（例）

```c
typedef enum {
    SOCKET_TYPE_DGRAM,
    SOCKET_TYPE_RAW
} t_socket_type;

typedef struct {
    int fd;
    t_socket_type type;
    int protocol;
} t_socket_info;

int create_icmp_socket(t_socket_info *sock_info) {
    // 1. DGRAM を試行
    sock_info->fd = socket(AF_INET, SOCK_DGRAM, IPPROTO_ICMP);
    if (sock_info->fd != -1) {
        sock_info->type = SOCKET_TYPE_DGRAM;
        return 0;
    }

    // 2. フォールバック条件をチェック
    if (errno == EAFNOSUPPORT || errno == EPROTONOSUPPORT || errno == EACCES) {
        // RAW ソケットにフォールバック
        sock_info->fd = socket(AF_INET, SOCK_RAW, IPPROTO_ICMP);
        if (sock_info->fd != -1) {
            sock_info->type = SOCKET_TYPE_RAW;
            return 0;
        }
    }

    return -1; // 両方失敗
}
```

## まとめ

iputils/ping の実装は、ユーザビリティと移植性を重視した設計となっており：

1. **自動的なソケットタイプ選択** - ユーザーが権限を意識する必要なし
2. **適切なフォールバック機能** - 古いカーネルや制限された環境での動作保証
3. **統一されたAPI** - ソケットタイプに依存しない上位層実装
4. **詳細なエラーメッセージ** - 問題解決のためのヒント提供

ft_ping プロジェクトでも、これらの設計思想を参考にすることで、より堅牢で使いやすい実装が可能になると考えられます。