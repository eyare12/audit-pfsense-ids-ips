# Commandes utilisées

## Test 31 (Windows, PowerShell)
Test-NetConnection google.com -Port 443
Test-NetConnection 10.1.1.1 -Port 443
ping 192.168.30.101

## Test 31 (Kali)
nmap -Pn 172.20.10.3
ping -c 3 10.1.1.100
ping -c 3 8.8.8.8

## Test 32 et 33 (serveur de test sur Kali)
echo 'uid=0(root) gid=0(root) groups=0(root)' > index.html
python3 -m http.server 8080
# Sur Windows :
curl.exe http://172.20.10.4:8080/index.html

## Visibilité HTTPS
openssl req -x509 -newkey rsa:2048 -nodes -keyout k.pem -out c.pem -days 1 -subj "/CN=test"
# Serveur HTTPS sur le port 8443, puis sur Windows :
curl.exe -k https://172.20.10.4:8443/index.html