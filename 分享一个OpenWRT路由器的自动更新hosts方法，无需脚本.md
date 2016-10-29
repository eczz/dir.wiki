01 06 * * * wget -q https://raw.githubusercontent.com/racaljk/hosts/master/hosts -O /etc/hosts --no-check-certificate ; /etc/init.d/dnsmasq restart

对于openwrt用户来说直接复制到计划任务页就可以，每天早上6：01可以更新一次hosts，不用下载脚本。

需安装最新版 wget，方法见：https://wiki.openwrt.org/doc/howto/wget-ssl-certs
 
opkg update
opkg install wget
 
mkdir -p /etc/ssl/certs
export SSL_CERT_DIR=/etc/ssl/certs
source /etc/profile

opkg install ca-certificates  # 证书会放在 /etc/ssl/certs 目录，一共大约 541Kb.