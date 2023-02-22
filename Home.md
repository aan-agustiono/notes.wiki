Welcome to the notes wiki!


My 1st Notes

- Docker Install (Ubuntu distro)
<pre>
apt update
apt install snmp snmpd vim ca-certificates curl gnupg lsb-release -y
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable" | tee /etc/apt/sources.list.d/docker.list > /dev/null
sudo apt update
sudo apt-get install docker-ce docker-ce-cli containerd.io docker-compose-plugin docker-compose -y 
sudo usermod -aG docker $USER && newgrp docker  
apt update
apt upgrade -y
</pre>