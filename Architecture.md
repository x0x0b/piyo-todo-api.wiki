# 構成図

OpenTofu (Terraformのフォーク)を用いて構成管理を実施。（UIは未実装）

![piyo-todo-architecture drawio](https://github.com/user-attachments/assets/59cb7fbb-5e90-4e86-bac7-9a62ed0cfb02)

# 検討

## VPC Endpoint の使用について

2021年頃にNATゲートウェイでもAWSサービス間の通信はインターネットを経由しないことが明文化されたとのこと。  
参考: https://future-architect.github.io/articles/20210618a/

上記を確認すると、料金的にVPC Endpointを単体使用・NATと併用よりも、NATゲートウェイ単体のみで構成するほうが良い

- AWSサービスの通信はNATゲートウェイ経由でも基本的にインターネットに出ない
- VPC Endpoint をサービスごとに作っていると料金がかさむ
- NAT Gatewayであればインターネット上のリソースにもアクセス可能になる
