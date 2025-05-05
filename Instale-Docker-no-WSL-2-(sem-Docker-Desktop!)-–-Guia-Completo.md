Quer usar Docker no Windows sem depender do Docker Desktop? Este passo a passo mostra como configurar tudo direto no **WSL 2** (Windows Subsystem for Linux), funcionando com **Bash, Zsh e PowerShell**.

---

## 1️⃣ Ativando o WSL 2

Se ainda não usa o WSL 2, siga os passos abaixo:

### No PowerShell (como Administrador):

```powershell
# Instalar o WSL com Ubuntu
wsl --install -d Ubuntu

# Definir WSL 2 como padrão
wsl --set-default-version 2
```

Ou instale o Ubuntu pela **Microsoft Store**.

### Atualizar o kernel do WSL:

👉 [Baixe o pacote do Kernel do WSL 2](https://aka.ms/wsl2kernel)

---

## 2️⃣ Instalando Docker no Ubuntu/Debian (WSL)

Abra o terminal WSL e execute:

### Atualize o sistema:

```bash
sudo apt update && sudo apt upgrade -y
```

### Instale dependências:

```bash
sudo apt install -y ca-certificates curl gnupg lsb-release
```

### Adicione a chave GPG do Docker:

```bash
sudo mkdir -p /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo tee /etc/apt/keyrings/docker.asc > /dev/null
sudo chmod a+r /etc/apt/keyrings/docker.asc
```

### Adicione o repositório do Docker:

```bash
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] \
  https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
```

### Instale o Docker:

```bash
sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

### Dê permissão ao seu usuário:

```bash
sudo usermod -aG docker $USER
newgrp docker
```

### Teste a instalação:

```bash
docker --version
```

---

## 3️⃣ Iniciando o Docker no WSL

O Docker **não inicia automaticamente** no WSL. Inicie manualmente com:

```bash
sudo service docker start
```

Verifique o status:

```bash
sudo service docker status
```

Teste com:

```bash
docker run hello-world
```

---

## 4️⃣ Iniciar Docker automaticamente no WSL

Evite iniciar manualmente toda vez. Edite o arquivo de inicialização do shell:

```bash
nano ~/.bashrc  # ou ~/.zshrc
```

Adicione no final:

```bash
sudo service docker start > /dev/null 2>&1
```

Salve, feche e recarregue:

```bash
source ~/.bashrc  # ou source ~/.zshrc
```

---

## 5️⃣ Usar Docker direto no PowerShell

Execute Docker sem entrar no WSL:

```powershell
wsl -d Ubuntu -- docker ps
```

### Crie um atalho no PowerShell:

```powershell
function docker { wsl -d Ubuntu -- docker $args }
```

Agora, você pode usar `docker` no PowerShell normalmente. 🎉

---

## ✅ Finalizando

Pronto! O Docker está funcionando no **WSL 2**, leve e sem precisar do Docker Desktop. Ideal para quem busca mais desempenho e controle no ambiente de desenvolvimento. 💪🐋

---

> 💡 Se esse guia te ajudou, compartilhe com a comunidade!
