# ft_ping: glibc使用許可に関する技術的判断

## 問題の概要

ft_pingプロジェクトにおいて、課題要件で「all libC is authorised」と明記されているが、glibcの使用が許可されるかどうかについて技術的な判断が必要となった。

## 技術的根拠

### 1. glibcの位置づけ

- **glibc（GNU C Library）** = 現代Linux系システムにおける標準的なlibC実装
- 従来のISO C標準ライブラリ + POSIX機能 + システムコール インターフェース
- Linux環境では事実上の標準libC

### 2. ft_pingの技術要件との整合性

Raw ICMPソケットの実装には以下のPOSIX機能が不可欠：

```c
#include <netinet/in.h>      // sockaddr_in, IPPROTO_ICMP
#include <netinet/ip_icmp.h> // struct icmp, ICMP_ECHO
#include <sys/socket.h>      // socket(), setsockopt()
#include <arpa/inet.h>       // inet_addr(), inet_ntoa()
```

### 3. 他学生の実装状況確認

Slack上の技術討議より：

- **hulefevr**: "glibcは基本的にlibc + システムコール。シグナル処理（sigaction）でPOSIX機能を使用"
- **vicgarci**: Raw socket + setsockopt()でTTL制御を実装
- **abied-ch**: カスタムIPヘッダー実装でglibc機能を活用

## 実装環境での確認結果

```bash
# システム環境確認
$ find /usr/include -name "netinet" -type d
/usr/include/netinet

$ dpkg -S /usr/include/netinet/ip_icmp.h 
libc6-dev:arm64: /usr/include/netinet/ip_icmp.h
```

## 技術的制約の整理

### ✅ 使用可能
- glibc提供の全ヘッダー（`<netinet/*>`, `<sys/*>`, `<arpa/*>`）
- POSIX準拠のシステムコール
- Raw socket操作
- オプション解析（`getopt`, `argp`）

### ❌ 使用禁止
- システムの`ping`コマンド実行
- 既存pingソースコードの参照・流用

## 意思決定

**結論**: glibcの使用を許可する

**理由**:
1. 現代Linux環境におけるlibCの標準実装
2. Raw ICMP実装に必要なPOSIX機能の提供
3. 課題要件「all libC is authorised」との整合性
4. 他学生の実装パターンとの一貫性

## 参考資料

- [POSIX.1-2017: netinet/in.h](https://pubs.opengroup.org/onlinepubs/9699919799/basedefs/netinet_in.h.html)
- [glibc Documentation](https://www.gnu.org/software/libc/manual/)
- [Slackログ](https://42born2code.slack.com/archives/C01HH8S372T/p1756479690708949) (2023年8月25日-30日)

---

**Tags**: `technical-decision` `glibc` `networking` `posix`