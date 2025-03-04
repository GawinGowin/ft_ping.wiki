https://www.infraexpert.com/study/tcpip4.html

| タイプ | コード | 内容 | 意味 | 種類 |
|--------|--------|------|------|------|
| 0 (Echo Reply) | 0 | Echo Reply | エコー応答 | Query |
| 3 (Destination Unreachable) | 0 | Net Unreachable | 宛先ネットワークに到達できない | Error |
| 3 (Destination Unreachable) | 1 | Host Unreachable | 宛先ホストに到達できない | Error |
| 3 (Destination Unreachable) | 2 | Protocol Unreachable | プロトコルに到達できない | Error |
| 3 (Destination Unreachable) | 3 | Port Unreachable | ポートに到達できない | Error |
| 3 (Destination Unreachable) | 4 | Fragment Needed and DF was Set | パケットの分割が必要であるが 分割禁止フラグ（DF)が 立っているので、パケットを破棄 | Error |
| 3 (Destination Unreachable) | 5 | Source Route Failed | ソースルーティングが失敗 | Error |
| 3 (Destination Unreachable) | 6 | Destination Network Unknown | 宛先ネットワークが不明 | Error |
| 3 (Destination Unreachable) | 7 | Destination Host Unkown | 宛先ホストが不明 | Error |
| 3 (Destination Unreachable) | 8 | Source Host Isolated | 送信元ホストが使用されていない | Error |
| 3 (Destination Unreachable) | 9 | Communication with Destination Network is Administratively Prohibited | 宛先ネットワークとの通信が管理上 禁止されている | Error |
| 3 (Destination Unreachable) | 10 | Communication with Destinaltion Host is Administratively Prohibited | 宛先ホストとの通信が管理上 禁止されている | Error |
| 3 (Destination Unreachable) | 11 | Destination Network Unreachable for ToS | 指定された優先制御値では、 宛先ネットワークに到達できない | Error |
| 3 (Destination Unreachable) | 12 | Destination Host Unreachable for ToS | 指定された優先制御値では、 宛先ホストに到達できない | Error |
| 3 (Destination Unreachable) | 13 | Communication Administratively Prohibited | 通信が管理上が禁止されている | Error |
| 3 (Destination Unreachable) | 14 | Host Precedence Violation | ホストの優先度が違反している | Error |
| 3 (Destination Unreachable) | 15 | Precedence cutoff in effect | 優先制御が事実上切断された | Error |
| 5 (Redirect) | 0 | Redirect Datagram for the Network | ネットワークへの最適経路変更を通知 | Error |
| 5 (Redirect) | 1 | Redirect Datagram for the Host | ホストへの最適経路変更を通知 | Error |
| 5 (Redirect) | 2 | Redirect Datagram for the ToS and Network | 優先制御でネットワークへの最適経路を通知 | Error |
| 5 (Redirect) | 3 | Redirect Datagram for the ToS and Host | 優先制御時にホストへの最適経路を通知 | Error |
| 8 (Echo Request) | 0 | Echo Request | エコー要求 | Query |
| 11 (Time Exceeded) | 0 | Time to Live exceeded in Transit | 転送中にTTLの値が超過した | Error |
| 11 (Time Exceeded) | 1 | Fragment Reassembly Time Exceeded | 分割パケットを組み立て中に時間が超過した | Error |