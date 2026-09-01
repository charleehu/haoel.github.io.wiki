Welcome to the haoel.github.io wiki!

### Cloudflare WARP写日志太多，/var/log/daemon.log和/var/log/syslog
#### 关闭日志：
1. 强制在配置中加入关闭日志的参数
* sudo mkdir -p /etc/systemd/system/warp-svc.service.d/
* echo -e "[Service]\nStandardOutput=null\nStandardError=null" | sudo tee /etc/systemd/system/warp-svc.service.d/override.conf

2. 让系统重载配置并重启 WARP
* sudo systemctl daemon-reload
* sudo systemctl restart warp-svc

#### 清理之前的日志：
* sudo truncate -s 0 /var/log/daemon.log
* sudo truncate -s 0 /var/log/syslog
