
```sh
apt install dnsmasq resolvconf
systemctl disable systemd-resolved
systemctl enable dnsmasq
systemctl enable resolvconf

# В /etc/NetworkManager/NetworkManager.conf (секция main):
dns=default
rc-manager=resolvconf

# Удаляем текущий симлинк /etc/resolv.conf
# Создаём новый симлинк: /run/dnsmasq/resolv.conf -> /etc/resolv.conf
# Перезагружаемся.
# Если не работает, то
# Удаляем текущий симлинк /etc/resolv.conf
# Создаём новый симлинк: /var/run/resolvconf/resolv.conf -> /etc/resolv.conf
# Перезагружаемся.
```
