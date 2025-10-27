#Gere a chave SSH (se ainda não fez)

ssh-keygen -t ed25519 -C "admin@azjob.com.br"

# 2. Adicione a chave ao GitHub:
# 2.1 Copie a chave
cat ~/.ssh/id_ed25519.pub

#2.3 Vá para:
https://github.com/settings/keys

# 2.4 Clique em "New SSH key"

# 2.5 Cole a chave e dê um nome (ex: WSL-Ubuntu)

# 3 Altere a URL remota do repositório para SSH:

git remote set-url origin git@github.com:azjob-ats/azjob-baas.git

git remote set-url origin git@github.com:azjob-ats/azjob-web.git

# 4. Teste com
git pull origin master

# 5. Teste a conexão com o GitHub
ssh -T git@github.com

# 6. baixe o arquivo ou crie o arquivo setup-dev.sh
Criar:
```sh
nano setup-dev.sh
```
Depois:

**Pressione Ctrl + O → para salvar**

**Pressione Enter → confirma o nome**

**Pressione Ctrl + X → para sair**

copie o conteudo do aquivo para dentro do [setup-dev.sh](https://raw.githubusercontent.com/azjob-ats/ubuntu-setup-dev/d504e726617abd9ed67b0ce4419b28ada374fede/setup-dev.sh?token=GHSAT0AAAAAADN77PTSQMA67RVJS2H2WP562H7WJVA)
```sh
#!/bin/bash
set -e  # Para parar se algum comando falhar

echo "==============================="
echo "🧩 Configurando ambiente DEV..."
echo "==============================="

# Atualiza pacotes
sudo apt update && sudo apt upgrade -y

# Instala dependências básicas
echo "📦 Instalando utilitários essenciais..."
sudo apt install -y curl wget git unzip zip ca-certificates gnupg lsb-release build-essential software-properties-common

# Instala Java (OpenJDK 21.0.2)
echo "🟢 Instalando Java (OpenJDK 21.0.2)"
curl -s "https://get.sdkman.io" | bash
source "$HOME/.sdkman/bin/sdkman-init.sh"
sdk version
sdk list java
sdk install java 21.0.2-tem
sdk use java 21.0.2-tem
sudo apt update && sudo apt upgrade -y
sudo mkdir -p /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg |
sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg

echo
"deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg]
https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable" |
sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
sudo apt update

# Configurações extras
echo "⚙️ Configurando variáveis de ambiente..."
echo "export JAVA_HOME=$(dirname $(dirname $(readlink -f $(which javac))))" >> ~/.bashrc
echo "export PATH=\$JAVA_HOME/bin:\$PATH" >> ~/.bashrc

# Instala docker
echo "🟢 Instalando docker"
sudo apt install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin -y
sudo curl -L "https://github.com/docker/compose/releases/latest/download/docker-compose-$(uname -s)-$(uname -m)"
-o /usr/local/bin/docker-compose
sudo chmod +x /usr/local/bin/docker-compose
docker-compose --version
sudo apt update
sudo apt install docker-compose -y
docker-compose --version
sudo systemctl start docker
sudo systemctl status docker

# Instala Node.js (via NodeSource)
echo "🟢 Instalando Node.js e npm..."
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.7/install.sh | bash
export NVM_DIR="$([ -z "${XDG_CONFIG_HOME-}" ] && printf %s "${HOME}/.nvm" || printf %s "${XDG_CONFIG_HOME}/nvm")"
[ -s "$NVM_DIR/nvm.sh" ] && \. "$NVM_DIR/nvm.sh"
nvm --version
nvm install 22
nvm use 22
node -v
npm -v

# Configura Git
echo "🐙 Configurando Git..."
git config --global user.name "Saulo McChelso"
git config --global user.email "admin@azjob.com.br"
git config --global core.editor "code --wait"

# Clona projetos
echo "📁 Clonando projeto do GitHub..."
if [ ! -d "$HOME/workspace" ]; then
  mkdir -p "$HOME/workspace"
fi
cd $HOME/workspace
git clone https://github.com/azjob-ats/azjob-web.git
git clone https://github.com/azjob-ats/azjob-baas.git

# Instala dependências do projeto (Front-End)
cd $HOME/workspace/azjob-web
echo "📦 Instalando dependências Front-End..."
npm install
npm run dev

# Instala dependências do projeto (Back-End)
cd $HOME/workspace/azjob-baas
echo "📦 Instalando dependências Back-End..."
sudo apt install maven
sudo docker-compose -f docker-compose-db.yml up -d
sudo docker start postgres-db
mvn clean install
mvn spring-boot:run

# Finalização
echo "✅ Instalação concluída!"
echo "Para aplicar variáveis de ambiente, rode: source ~/.bashrc"
```
# 7. Torne o script executável
```sh
chmod +x setup-dev.sh
```

# 8. Execute a reinstalação completa
```sh
./setup-dev.sh
```

   
