# vpn-ifsc-fln-openfortivpn

Tutorial de como utilizar o **openfortivpn** para conectar na VPN de Florianópolis do IFSC.

## Pré-requisitos

- Sistema operacional Linux (testado no Ubuntu/Debian e Arch Linux)
- Credenciais de acesso à VPN do IFSC (usuário e senha institucionais)
- Acesso `sudo` na máquina

## Instalação do openfortivpn

### Ubuntu / Debian

```bash
sudo apt update
sudo apt install openfortivpn
```

### Arch Linux

```bash
sudo pacman -S openfortivpn
```

### Fedora

```bash
sudo dnf install openfortivpn
```

### Compilação a partir do código-fonte

Caso sua distribuição não disponibilize o pacote, consulte as instruções em:  
<https://github.com/adrienverge/openfortivpn>

## Configuração

Crie o arquivo de configuração em `/etc/openfortivpn/config` (ou em qualquer caminho de sua preferência):

```bash
sudo nano /etc/openfortivpn/config
```

Adicione o seguinte conteúdo, substituindo os valores pelos dados reais:

```
host = vpn.fln.ifsc.edu.br
port = 443
username = SEU_USUARIO
password = SUA_SENHA
```

> **Dica:** Para não armazenar a senha em texto plano, omita a linha `password =`. O openfortivpn irá solicitá-la interativamente a cada conexão.

### Permissões do arquivo de configuração

Proteja o arquivo para que apenas o root possa lê-lo:

```bash
sudo chmod 600 /etc/openfortivpn/config
```

## Conectando à VPN

Execute o comando abaixo para iniciar a conexão:

```bash
sudo openfortivpn -c /etc/openfortivpn/config
```

Se preferir não usar um arquivo de configuração, passe os parâmetros diretamente:

```bash
sudo openfortivpn vpn.fln.ifsc.edu.br:443 --username=SEU_USUARIO
```

Quando a conexão for estabelecida com sucesso, você verá uma mensagem semelhante a:

```
INFO:   Connected to gateway.
INFO:   Tunnel is up and running.
```

## Desconectando

Para encerrar a conexão, pressione `Ctrl + C` no terminal onde o openfortivpn está em execução.

## Solução de problemas

| Sintoma | Possível causa | Solução |
|---|---|---|
| `ERROR: Bad credentials.` | Usuário ou senha incorretos | Verifique as credenciais no arquivo de configuração |
| `ERROR: SSL_connect failed` | Certificado não confiável | Adicione `trusted-cert = <hash>` ao arquivo de configuração (o hash é exibido na mensagem de erro) |
| Sem acesso à internet após conectar | Roteamento padrão alterado | Verifique as rotas com `ip route` e ajuste conforme necessário |
| `ERROR: Failed to connect to ...` | Firewall bloqueando a porta 443 | Certifique-se de que a porta 443 (HTTPS) está liberada na sua rede |

## Referências

- Repositório oficial do openfortivpn: <https://github.com/adrienverge/openfortivpn>
- IFSC – Instituto Federal de Santa Catarina: <https://www.ifsc.edu.br>
