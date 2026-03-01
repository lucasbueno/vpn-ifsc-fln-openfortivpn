# Configuração VPN IFSC - Florianópolis (Linux)

Este guia descreve como instalar e configurar o `openfortivpn` para acesso remoto aos recursos da VPN IFSC-FLN, feito com base no Ubuntu 22.04.

## 1. Instalação

Abra o terminal e instale o pacote necessário:

```bash
sudo apt update
sudo apt install openfortivpn -y

```

## 2. Criação do Arquivo de Configuração

Vamos criar um arquivo específico para o campus para evitar conflitos com outras conexões.

1. Crie o diretório de configurações (caso não exista):
```bash
sudo mkdir -p /etc/openfortivpn/

```


2. Crie e edite o arquivo `ifsc-fln.conf`:
```bash
sudo nano /etc/openfortivpn/ifsc-fln.conf

```


3. Cole o seguinte conteúdo (ajuste seu usuário e, opcionalmente, sua senha):
```text
host = vpn.florianopolis.ifsc.edu.br
port = 10443
username = SEU_USUARIO_DO_IFSC
# password = SUA_SENHA (opcional: se remover esta linha, ele pedirá a senha toda vez)

set-dns = 1
pppd-use-peerdns = 1

```


*Para salvar no Nano: `Ctrl + O`, `Enter` e `Ctrl + X`.*
4. **Segurança:** Restrinja a leitura do arquivo apenas ao root:
```bash
sudo chmod 600 /etc/openfortivpn/ifsc-fln.conf

```



## 3. Criando o Atalho (Alias)

Para facilitar o uso diário, vamos criar o comando `IFSC-FLN`.

1. Abra o arquivo de configuração do seu terminal:
```bash
nano ~/.bashrc

```


2. Vá até o final do arquivo e adicione esta linha:
```bash
alias IFSC-FLN='sudo openfortivpn -c /etc/openfortivpn/ifsc-fln.conf'

```


3. Atualize seu terminal para reconhecer o novo comando:
```bash
source ~/.bashrc

```



---

## Como usar

Agora, sempre que precisar se conectar, basta digitar no terminal:

```bash
IFSC-FLN

```

> **Dica:** Para desconectar, basta voltar ao terminal onde o comando está rodando e apertar `Ctrl + C`.

---
