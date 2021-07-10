Jenkinsにおいて、以下のノードを使用

# Node
## Master
## Agent
### LinuxAgent
#### root(ユーザ）- ビルドには使用しない。LinuxAgentの環境設定時にrootユーザとしてログインする(dockerから、またはMasterノードからsshログイン)
#### jenkins
##### /home/jenkins
##### /var/BUILDTOOLS/JENKINS
jenkinsユーザが利用するために、openssl、rubyなどをインストールする
OPENSSL
OPENSSL/SRC/openssl-0.9.8zh
OPENSSL/ubuntu
OPENSSL/ubuntu/bin
OPENSSL/ubuntu/include
OPENSSL/ubuntu/lib
OPENSSL/ubuntu/openssl

apt_get install 