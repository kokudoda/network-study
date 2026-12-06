packet tracer 手順



「Cisco Packet Tracer 設定メモ — VLAN・ルーティング・拠点間VPN」



「Packet TracerでVLANやVPNを構築したときの、自分用の手順メモです。IPアドレスや鍵は例です」



・enable

・configure terminal

・interface インターフェースの名前



で設定に入れる



\--------------------------------------------------------------------------------------------------------------------

1.VLANの設定

・enable

・configure terminal



・vlan 10

・name VLAN10

・exit

　　これを必要な分だけ繰り返す(10とかは20,30とかに変える)

・show vlan brief　で確認



2.VLAN割り当て

・configure terminal

・interface \[インターフェース名(例えばFastEthernet0/0)]

・switchport mode access

・switchport access vlan \[vlanの名前]

・exit

・show vlan briefで確認



3.ルーターでルーティングしてVLAN間通信をする場合

・switchで　configure terminal

・interface \[ルーターと接続されているポート]

・switchport mode trunk

・exit

・show interface trunk　で確認

こんなかんじの表示↓がでたらok



&#x09;Switch#show interface trunk

&#x09;Port Mode Encapsulation Status Native vlan

&#x09;Fa0/4 on 802.1q trunking 1



&#x09;Port Vlans allowed on trunk

&#x09;Fa0/4 1-1005



&#x09;Port Vlans allowed and active in management domain

&#x09;Fa0/4 1,10,20



&#x09;Port Vlans in spanning tree forwarding state and not pruned

&#x09;Fa0/4 1,10,20　



・ルーターで configure terminal

・interface スイッチと接続されているポート.10   VLAN10用のサブインターフェース

&#x20;　　　　　　　　　　　　　　　　これはひとつの物理インターフェースを仮想的に分割したもの



・encapsulation dot1Q 10                         VLAN10のタグを認識（VLAN10と紐付ける）

・ip address 192.168.10.254 255.255.255.0　　　  VLAN10のゲートウェイ

・exit



・interface スイッチと接続されているポート.20

・encapsulation dot1Q 20

・ip address 192.168.20.254 255.255.255.0

・exit



\-----------------------------------------------------------------------------------------------------------------

ルーターの設定

・enable

・configure terminal

・interface \[例えばGigabitEthernet0/0]

・ip address \[そのネットワーク部のIPアドレス設定] \[サブネットマスク]

・no shutdown



〇ルーター同士の接続(ルーティングテーブル作成)

・enable

・configure terminal

・ip route \[宛先ネットワークアドレス] \[宛先ネットワークアドレスのマスク] \[宛先ネットワークに送ってくれるルーターのIPアドレス]

&#x20;(ip route 192.168.20.0 255.255.255.0 192.168.30.10 　この場合、192.168.20.0というネットワークに属するPCと通信する場合は、192.168.30.10というルーターに送るということ)



ーーーーーーーーーーーーーーーーーーーーーーーーーーーーーーーーーーーーーーーーーーーーーーーーーーーー

拠点間VPN(ルーター同士の設定) 1841

１．IKE(Internet Key Exchange)ポリシーの設定。鍵を交換するときの設定でVPNの接続を確立するのに使う (フェーズ1)

・crypto isakmp policy 10   	IKE(Internet Key Exchange：鍵交換)のポリシーを作る。10は最優先(数字が小さいほど優先度が高い)

・encryption aes				ISAKMPでやりとりする情報をどう暗号化するのか(AESは暗号化アルゴリズムのひとつ)

・hash sha 					ISAKMPでやりとりする情報をどのように改ざんから守るのか(ハッシュ関数)

・authentication pre-share      接続相手の認証方法

・group 2                                     	鍵交換方式の指定(Diffie-Hellman鍵共有方式。値がおおきくなるほど安全だが処理負荷も重くなる)



2.暗号鍵の設定

・crypto isakmp key \[鍵の文字列(例:cisco123)] address \[続相手のルーターのアドレス]



3.データ通信の暗号化方式(フェーズ2)

・crypto ipsec transform-set MYSET esp-aes esp-sha-hmac		MYSET：トランスフォームセット名 esp-aes：データをAESで暗号化 esp-sha-hmac：整合性をSHAで確認　　ESPはカプセル化プロトコルのひとつ



4.　VPNで暗号化する通信を指定

・access-list 100 permit ip  \[拠点Aのネットワークアドレス]  \[0.0.0.255] \[拠点Bのネットワークアドレス] \[0.0.0.255]



5\. クリプトマップの設定

・crypto map MYMAP 10 ipsec-isakmp　　　MYMAP(クリプトマップの名前)  10(優先度)  ipsec-isakmp(IKEを使ってIPsecを設定)

・set peer 10.0.0.2                                                 VPN接続する相手の指定

・set transform-set MYSET                             　トランスフォームセット(MYSET)を適用

・match address 100     　　　　　　　　　さっきのアクセスリスト100(4.のやつ)を適用



6.　適応するインターフェースの指定

・interface FastEthernet0/0

・crypto map MYMAP

　→ISAKMP  is  ONと出力されると完了

