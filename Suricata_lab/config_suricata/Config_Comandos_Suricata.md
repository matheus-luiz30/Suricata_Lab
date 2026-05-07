identificar interface de rede: 
ip a

mudar as interface padrão:
cd /etc/suricata/ && sudo nano suricata.yaml

startar suricata:
sudo systemctl enable suricata

atualizar rules:
sudo suricata-update
