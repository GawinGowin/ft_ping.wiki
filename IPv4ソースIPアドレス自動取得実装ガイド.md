# IPv4ソースIPアドレス自動取得方法

## 概要

RAWソケットでpingを実装する際、送信パケットに適切なソースIPアドレスを設定する必要があります。iputilsのpingでは、UDPプローブソケットを使ってカーネルにルーティングテーブルから最適なソースIPを選択させる巧妙な方法を使用しています。

## 実装方法

### 1. プローブソケットの作成

```c
int probe_fd = socket(AF_INET, SOCK_DGRAM, 0);
if (probe_fd < 0)
    error(2, errno, "socket");
```

UDPソケット（SOCK_DGRAM）を作成します。このソケットは実際の通信には使用せず、ルーティング情報の取得のみに使用します。

### 2. デバイスバインド（オプション）

```c
if (device_name) {
    // SO_BINDTODEVICEでネットワークインターフェースを指定
    setsockopt(probe_fd, SOL_SOCKET, SO_BINDTODEVICE,
               device_name, strlen(device_name) + 1);
}
```

特定のネットワークインターフェース（eth0, wlan0など）を指定する場合に使用します。

### 3. 宛先への接続

```c
struct sockaddr_in dst = rts->whereto;  // ping対象の宛先
dst.sin_port = htons(1025);             // 適当なポート番号

if (connect(probe_fd, (struct sockaddr *)&dst, sizeof(dst)) == -1) {
    error(2, errno, "connect");
}
```

宛先アドレスに対して`connect()`を実行します。UDPソケットなので実際にはパケットは送信されませんが、カーネルがルーティングテーブルを参照して最適なソースIPアドレスを選択します。

### 4. ソースIPアドレスの取得

```c
struct sockaddr_in source;
socklen_t alen = sizeof(source);

if (getsockname(probe_fd, (struct sockaddr *)&source, &alen) == -1)
    error(2, errno, "getsockname");

source.sin_port = 0;  // ポート番号はクリア
close(probe_fd);
```

`getsockname()`でカーネルが選択したソースIPアドレスを取得します。

## 完全なコード例

```c
struct sockaddr_in get_source_address(struct sockaddr_in *dest, const char *device) {
    struct sockaddr_in source = {0};
    int probe_fd = socket(AF_INET, SOCK_DGRAM, 0);

    if (probe_fd < 0) {
        error(2, errno, "socket");
    }

    // デバイス指定がある場合
    if (device) {
        if (setsockopt(probe_fd, SOL_SOCKET, SO_BINDTODEVICE,
                       device, strlen(device) + 1) == -1) {
            error(2, errno, "SO_BINDTODEVICE");
        }
    }

    // 宛先への接続（パケットは実際には送信されない）
    struct sockaddr_in dst = *dest;
    dst.sin_port = htons(1025);

    if (connect(probe_fd, (struct sockaddr *)&dst, sizeof(dst)) == -1) {
        error(2, errno, "connect");
    }

    // カーネルが選択したソースIPを取得
    socklen_t alen = sizeof(source);
    if (getsockname(probe_fd, (struct sockaddr *)&source, &alen) == -1) {
        error(2, errno, "getsockname");
    }

    source.sin_port = 0;
    close(probe_fd);
    return source;
}
```

## 利点

1. **自動ルーティング**: カーネルのルーティングテーブルに従って最適なソースIPが自動選択される
2. **マルチホーム対応**: 複数のネットワークインターフェースがある環境でも適切に動作
3. **ポータブル**: Linux/Unix系OSで一般的に使用できる標準的な方法

## 使用場面

- RAWソケットを使用したICMPパケット送信
- カスタムプロトコルの実装
- ネットワーク診断ツールの開発

## 参考

- iputils ping.c:854-897
- RFC 1122 (Host Requirements)