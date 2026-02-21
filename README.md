# chromebook-pipboy-setup
# 🛠️ Chromebook Survival DX: Pip-Boy Setup Manual

2026年の「情報の荒野」を生き抜くための、低スペックChromebook専用・環境構築ガイドです。
本リポジトリでは、標準のChromebookをGCP（Google Cloud）と直結した司令塔「Pip-Boy」へとデバッグする手順を公開します。

## ☢️ Concept: サバイバルとしてのIT
贅沢な高スペックPCは不要。
「持たざる者」が、数万円の中古Chromebookとクラウドの力だけで、世界と対等に渡り合うためのタクティカルな設定を目指します。

## 📋 Prerequisites (必要な装備)
- **Device:** Chromebook (Linux開発環境が有効なもの)
- **OS:** ChromeOS (Debian-based Linux container)
- **Mindset:** 既存の仕組みに頼らず、自らラインを引く意志

## 🚀 Setup Sequence

### 1. Vault (Linux) の開放
[設定] > [デベロッパー] からLinux環境を有効化し、ターミナルを起動します。

### 2. GCP (Vault-Tec) へのアップリンク
Google Cloud CLIを導入し、クラウド資源への直接アクセスを確立します。

```bash
# リポジトリと鍵の設定
curl [https://packages.cloud.google.com/apt/doc/apt-key.gpg](https://packages.cloud.google.com/apt/doc/apt-key.gpg) | sudo gpg --dearmor -o /usr/share/keyrings/cloud.google.gpg
echo "deb [signed-by=/usr/share/keyrings/cloud.google.gpg] [https://packages.cloud.google.com/apt](https://packages.cloud.google.com/apt) cloud-sdk main" | sudo tee -a /etc/apt/sources.list.d/google-cloud-sdk.list

# インストール
sudo apt-get update && sudo apt-get install google-cloud-cli -y

# 初期化とログイン
gcloud init
