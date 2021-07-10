# Master
# Agent
## LinuxAgent
### root(ユーザ）- ビルドには使用しない。LinuxAgentの環境設定時にrootユーザとしてログインする(dockerから、またはMasterノードからsshログイン)
### jenkins(ユーザ) - 環境設定とビルドに使用。
#### /home/jenkins
#### /var/BUILDTOOLS/JENKINS
- jenkinsユーザが利用する、openssl、rubyなどのインストール先
- rootユーザでインストールした場合、ファイル、ディレクトリの所有者、パーミッションの関係で意図した結果が得られない場合がある
(rubyでgemのインストールに失敗など)。それを避けるために、jenkinsユーザとしてインストールするようにした。
- Dockerfile内でインストールしておくパッケージ 
 - apt-get install -y build-essential git curl wget bzip2 zlib1g-dev libssl-dev libreadline-dev
- OPENSSL
- OPENSSL/SRC/openssl-0.9.8zh
- OPENSSL/ubuntu
- OPENSSL/ubuntu/bin
- OPENSSL/ubuntu/include
- OPENSSL/ubuntu/lib
- OPENSSL/ubuntu/openssl
- ANYENV
#### ~/
- . ~/.bashrcを実行(ログイン時に実行されない？ため）
- ~/.bashrc
-- opensslbuild　opensslのビルド
-- rbenvxall 環境変数RUBY_VERS_ALLに指定されたバージョン群(20,21,22,23,24,25,26,27,30)のrubyをrbenvを介してインストール
-- rbenvx 環境変数RUBY_VERSに指定されたバージョン群(20,21,22,23,24,25,26,27)のrubyをrbenvを介してインストール
-- unrbenvy 引数で指定したバージョンのrubyをrbenvを介してアンインストール
-- rbenvy 引数で指定したバージョンの(適切なOpenSSL付きの)rubyをrbenvを介してインストール

-- install_anyenv anyenvのインストール
- ~/.base 環境変数の設定
- ~/.openssl_ver 環境変数の設定(ビルド対象のOpenSSLのバージョン)
- ~/.dist_ubuntu 環境変数の設定(ビルド対象のLinuxディストリビューション)
apt_get install 