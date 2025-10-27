#!/bin/bash
set -e  # Para parar se algum comando falhar

echo "==============================="
echo "🧩 Configurando ambiente DEV..."
echo "==============================="

# Atualiza pacotes
sudo apt update && sudo apt upgrade -y

# 1️⃣ Instala dependências básicas
echo "📦 Instalando utilitários essenciais..."
sudo apt install -y curl wget git unzip zip ca-certificates gnupg lsb-release build-essential software-properties-common

# 2️⃣ Instala Node.js (via NodeSource)
echo "🟢 Instalando Node.js e npm..."
curl -fsSL https://deb.nodesource.com/setup_20.x | sudo -E bash -
sudo apt install -y nodejs

# 3️⃣ Instala Java (OpenJDK 17, por exemplo)
echo "☕ Instalando Java (OpenJDK 17)..."
sudo apt install -y openjdk-17-jdk

# 4️⃣ Instala Angular CLI globalmente (opcional)
echo "🅰️ Instalando Angular CLI..."
sudo npm install -g @angular/cli

# 5️⃣ Configura Git
echo "🐙 Configurando Git..."
git config --global user.name "Seu Nome"
git config --global user.email "seu-email@exemplo.com"
git config --global core.editor "code --wait"

# 6️⃣ Clona seu projeto
echo "📁 Clonando projeto do GitHub..."
if [ ! -d "$HOME/dev" ]; then
  mkdir -p "$HOME/dev"
fi
cd $HOME/dev
git clone https://github.com/seu-usuario/seu-projeto.git

# 7️⃣ Instala dependências do projeto (Node)
cd seu-projeto
echo "📦 Instalando dependências npm..."
npm install

# 8️⃣ (Opcional) Configurações extras
echo "⚙️ Configurando variáveis de ambiente..."
echo "export JAVA_HOME=$(dirname $(dirname $(readlink -f $(which javac))))" >> ~/.bashrc
echo "export PATH=\$JAVA_HOME/bin:\$PATH" >> ~/.bashrc

# 9️⃣ Finalização
echo "✅ Instalação concluída!"
echo "Para aplicar variáveis de ambiente, rode: source ~/.bashrc"

🧰 Torne o script executável
```sh
chmod +x setup-dev.sh
```
⚡ Execute a reinstalação completa
```sh
./setup-dev.sh
```
#### 💡 Ele vai configurar tudo automaticamente — Node, npm, Java, Git, Angular e clonar seu projeto.
