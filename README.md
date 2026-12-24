<div align="center">

# CIMut Agent — Releases

**Binários e instalador do agente do CIMut.**

O agente roda em cada nó do seu OpenStack e executa, sob o comando do CIMut, as operações de uma
campanha de injeção de falhas: ler e alterar código, observar os serviços e desfazer tudo depois.

![Linux](https://img.shields.io/badge/Linux-x86__64-FCC624?logo=linux&logoColor=black)
![Windows](https://img.shields.io/badge/Windows-exe-0078D6?logo=windows&logoColor=white)
![Sem Python](https://img.shields.io/badge/Python-n%C3%A3o%20necess%C3%A1rio-555)

[Início rápido](#início-rápido) · [O que o agente faz](#o-que-o-agente-faz) · [Configuração](#configuração) · [Operação](#operação) · [Arquivos](#arquivos-de-cada-release)

</div>

---

- **Um comando por nó.** O instalador baixa o binário e cria o serviço no systemd.
- **Detecta o ambiente.** Kolla-Ansible (Docker), DevStack ou serviços systemd, e o papel do nó
  (controller, network, compute, all-in-one).
- **Seguro por padrão.** Só aceita comandos do dono do token. Faz backup antes de cada mudança,
  confere a linha antes de escrever, e guarda um diário local de tudo o que aplicou.

---

## Início rápido

1. Na interface do CIMut, clique em **Gerar token** no painel de nós e copie o token.
2. Em cada nó (controller, network, compute):

   ```bash
   curl -fsSL https://github.com/AgiuG/cimut-agent-releases/releases/latest/download/install.sh | sudo bash
   ```

O script:
1. pergunta a URL do servidor CIMut, o nome do agente e o token;
2. instala o binário em `/opt/cimut/`;
3. registra e inicia o serviço `cimut-agent`.

Sem perguntas (instaladores novos): `curl -fsSL .../install.sh | sudo CIMUT_USER_TOKEN=<token> CIMUT_SERVER_URL=wss://<sua-api>/api/agent/connect bash`. O `sudo` descarta variáveis exportadas, por isso elas vão depois dele. A configuração fica em `/opt/cimut/agent.env` (0600) e é reaproveitada ao reinstalar.

Em seguida, o nó aparece na interface.

> **Requisitos:** Linux com systemd e `curl`, executado como root. Não precisa de Python.

---

## O que o agente faz

| Área | O que faz |
| --- | --- |
| **Mutação** | Troca uma linha por vez, com backup, conferência do conteúdo esperado e checagem de sintaxe |
| **Reversão** | Restaura arquivos dos backups e reinicia os serviços |
| **Impacto** | Estado dos serviços, erros nos logs, sondas de API e carga de trabalho com recursos de teste apagados ao final |
| **Base de conhecimento** | Lê o código instalado (sem executá-lo) para conferir ou gerar a base usada pela IA |
| **Diário** | Registro local, em JSON Lines, de mutações, restaurações e campanhas |

---

## Configuração

| Variável | Padrão | Descrição |
| --- | --- | --- |
| `CIMUT_USER_TOKEN` | *(obrigatória)* | Token gerado na interface; vincula o agente à sua conta |
| `CIMUT_SERVER_URL` | `wss://cimut-api.onrender.com/api/agent/connect` | Endereço do servidor CIMut |
| `CIMUT_AGENT_NAME` | hostname + sufixo | Nome do agente |
| `CIMUT_PROBE_OPENRC` | `/etc/kolla/admin-openrc.sh` | Credenciais (só `export OS_...=...`) para sondas e carga de trabalho |
| `CIMUT_AGENT_DATA_DIR` | `/var/lib/cimut-agent` | Diário e bases guardadas |

Para mudar depois da instalação, edite `/opt/cimut/agent.env` (instalações antigas:
`/etc/systemd/system/cimut-agent.service`, seguido de `systemctl daemon-reload`) e rode
`systemctl restart cimut-agent`.

---

## Operação

```bash
systemctl status cimut-agent       # estado
journalctl -u cimut-agent -f       # logs em tempo real
systemctl restart cimut-agent      # reiniciar
systemctl stop cimut-agent         # parar
```

**Atualizar:** rode o instalador de novo; ele baixa a última release e reaproveita a configuração de
`/opt/cimut/agent.env`. O diário e as bases guardadas ficam em `/var/lib/cimut-agent` e são mantidos.

---

## Arquivos de cada release

| Arquivo | Descrição |
| --- | --- |
| `local_agent_linux` | Binário Linux x86_64 (glibc 2.28 ou mais nova) |
| `local_agent_windows.exe` | Executável Windows |
| `install.sh` | Instalador para Linux com systemd |

---

## Aviso

O agente altera código de serviços em execução e reinicia serviços. Instale-o só em ambientes de
teste seus ou com autorização explícita, e com backups.
