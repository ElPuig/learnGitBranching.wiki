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
A partir d'aquest punt, obrint un navegador dins el host i apuntant a l'adreça IP del contenidor, s'hauria de poder accedir al simulador. 