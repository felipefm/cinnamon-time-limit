# 🎮 LanHouse Script (Cinnamon/Linux Mint)
Um script de controle de tempo de tela (Parental Control) à prova de falhas, ultraleve e inteligente, construído especificamente para resolver os bugs de rastreio de inatividade em ambientes Linux Mint (Cinnamon).

## 🛑 O Problema
Ferramentas tradicionais de controle de tempo (como Timekpr-nExT ou Malcontent) costumam falhar no Linux Mint. O motivo? O ambiente Cinnamon não avisa o núcleo do Linux (`logind`) quando a tela é bloqueada via `Super + L`. Resultado: o tempo da criança continua sendo descontado injustamente enquanto o computador está bloqueado.

## 💡 A Solução
Este projeto abandona interfaces gráficas bugadas e utiliza uma abordagem "Lan House" raiz via terminal e `systemd`. 
O script faz uma auditoria a cada 60 segundos com uma regra inteligente: ele verifica não apenas se o usuário está logado, mas faz um *grep* direto no processo `cinnamon-screensaver`. 
* Tela em uso = Desconta 1 minuto.
* Tela bloqueada (`Super + L`) = O tempo congela automaticamente.
* Saldo zero = Derruba a sessão (`pkill`) imediatamente.

---

## ⚙️ Como Instalar e Configurar

### Passo 1: O "Banco" de Minutos
Vamos criar o arquivo protegido que guardará o saldo (em minutos).
Substitua `nome_do_usuario` pelo usuário alvo (ex: `isaac`).

```bash
# Cria o arquivo com 120 minutos (2 horas) iniciais
sudo bash -c 'echo "120" > /etc/saldo_nome_do_usuario.txt'

# Protege o arquivo contra edições não autorizadas
sudo chmod 644 /etc/saldo_nome_do_usuario.txt
````

### Passo 2: O Motor (Script)

Crie o arquivo do script que fará o controle:
```
sudo nano /usr/local/bin/lanhouse.sh
```

Cole o código abaixo (lembre-se de alterar a variável `USUARIO` para o nome correto):
```
#!/bin/bash

# COLOQUE AQUI O NOME DO USUÁRIO QUE SERÁ CONTROLADO
USUARIO="nome_do_usuario"
ARQUIVO="/etc/saldo_${USUARIO}.txt"
UID_USUARIO=$(id -u "$USUARIO")

# Verifica se o arquivo existe, se não, cria com 0
if [ ! -f "$ARQUIVO" ]; then
    echo "0" > "$ARQUIVO"
fi

while true; do
    SALDO=$(cat $ARQUIVO)
    
    # CENA 1: Acabou a ficha (Saldo Zero)
    if [ "$SALDO" -le 0 ]; then
        if loginctl list-sessions | grep -wq "$USUARIO"; then
            pkill -KILL -u "$USUARIO"
        fi
        sleep 5
        continue
    fi

    # CENA 2: Tem ficha!
    if loginctl list-sessions | grep -wq "$USUARIO"; then
        if ! pgrep -u "$USUARIO" -f "cinnamon-screensaver" > /dev/null; then
            
            # 1º PASSO: Subtrai o minuto atual primeiro
            SALDO=$((SALDO - 1))
            
            # 2º PASSO: Verifica alarmes de tela
            if [ "$SALDO" -eq 5 ]; then
                sudo -u "$USUARIO" DISPLAY=:0 DBUS_SESSION_BUS_ADDRESS="unix:path=/run/user/${UID_USUARIO}/bus" notify-send -u critical -i clock "Lan House" "Atenção! Faltam apenas 5 MINUTOS."
            elif [ "$SALDO" -eq 1 ]; then
                sudo -u "$USUARIO" DISPLAY=:0 DBUS_SESSION_BUS_ADDRESS="unix:path=/run/user/${UID_USUARIO}/bus" notify-send -u critical -i error "O tempo acabou!" "O sistema será bloqueado em 60 segundos. SALVE SEU TRABALHO OU JOGO AGORA!"
            fi
            
            # 3º PASSO: Salva no arquivo
            echo "$SALDO" > $ARQUIVO
            
            # 4º PASSO: Derruba na hora se zerar
            if [ "$SALDO" -le 0 ]; then
                pkill -KILL -u "$USUARIO"
            fi
        fi
    fi
    
    sleep 60
done
```


Dê permissão de execução:
```
sudo chmod +x /usr/local/bin/lanhouse.sh
```

### Passo 3: Criar o Serviço (Daemon)

Para rodar silenciosamente no background com zero impacto de performance:
```
sudo nano /etc/systemd/system/lanhouse.service
```

Cole o conteúdo:
```
[Unit]
Description=Gerenciador de Tempo Lan House (Cinnamon)
After=systemd-logind.service

[Service]
ExecStart=/usr/local/bin/lanhouse.sh
Restart=always
User=root

[Install]
WantedBy=multi-user.target
```

Ative e inicie o serviço:

```
sudo systemctl enable lanhouse
sudo systemctl start lanhouse
```

---

## 🕹️ Como Administrar (Painel do Gerente)

Você pode gerenciar o tempo via SSH de qualquer dispositivo na rede usando comandos simples.

**Ver o tempo restante:**
```
cat /etc/saldo_nome_do_usuario.txt
```

**Adicionar tempo (ex: dar +30 minutos):**
```
sudo bash -c 'echo "$(( $(cat /etc/saldo_nome_do_usuario.txt) + 30 ))" > /etc/saldo_nome_do_usuario.txt'
```

**Zerar o tempo e bloquear a máquina (Castigo imediato):**
```
sudo bash -c 'echo "0" > /etc/saldo_nome_do_usuario.txt'
```

---

## 💬 Contato

Foi um desafio e tanto fazer a engenharia reversa do protetor de tela para chegar nessa solução blindada. Se esse script ajudou você a montar a sua própria "Lan House" em casa, ou se tiver dúvidas sobre como adaptar para outras interfaces (MATE, XFCE), me mande um alô!

📱 **Telegram:** [@felipefm](https://www.google.com/search?q=https://t.me/felipefm&authuser=1)
