Contingut original de la wiki amb instruccions i descripció de les comandes: https://github.com/pcottle/learnGitBranching/wiki

# Desplegament dins un contenidor LXC / Incus
Es faran servir d'exemples comandes amb `incus`, però es pot fer servir `lxc` indistintament. 

## A la màquina host
```
incus launch images:ubuntu/24.04 LearnGitBranching
incus exec LearnGitBranching -- /bin/bash
```
## Al contenidor
```
apt install git nodejs npm apache2 nano openssh-server -y
npm install -g yarn gulp-cli
cd /var/www
rm -rf html
git clone https://github.com/ElPuig/learnGitBranching.git html
cd html

yarn install
npx --yes browserslist@latest --update-db
yarn gulp fastBuild
```
A partir d'aquest punt, obrint un navegador dins l'amfitrió i apuntant a l'adreça IP del contenidor, s'hauria de poder accedir al simulador. 

# Activar l'accés al contenidor via SSH per a desenvolupar amb Visual Studio Code
## A la màquina host
```
incus exec LearnGitBranching -- /bin/bash
```
## Al contenidor
```
sudo passwd root
sudo nano /etc/ssh/sshd_config
```
Modificar la línia ` PermitRootLogin` perquè quedi com ` PermitRootLogin yes`.
```
sudo systemctl restart ssh
```
## Opcional: a la màquina host
Si es vol poder accedir via hostname en comptes de fer servir la IP del contenidor:
1. Comprovar la IP del contenidor amb la comanda `incus list`.
2. Editar el fitxer de hosts amb la comanda `nano /etc/hosts`.
3. Afegir una línina del tipus `<ip_contenidor>   	<hostname>`. Per exemple: `10.96.236.197   	git-sim`.
4. Guardar el fitxer.

## Opcional: a la màquina host
Si es vol que es pugui accedir al contenidor via SSH sense que demani password.
1. Generar les claus, **només si no s'ha fet mai**: `ssh-keygen -t rsa`.
2. Copiar la clau pública al contenidor: `ssh-copy-id -i $HOME/.ssh/id_rsa.pub root@git-sim`.