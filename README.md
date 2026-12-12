# 🛡️ Blue Team Lab

Meu laboratório de **defesa cibernética**, montado no meu notebook para praticar o trabalho de um analista de SOC: coletar logs, criar detecções, investigar alertas e responder a incidentes.

Este repositório é o diário de um plano de estudos de 24 semanas. Cada sessão gera uma nota curta, e cada fase termina com uma entrega prática. O lado ofensivo do mesmo laboratório está em [homelab-pentest](https://github.com/Gbo-barreto/homelab-pentest), e os writeups de plataformas estão em [ctf-writeups](https://github.com/Gbo-barreto/ctf-writeups).

## 🏗️ Arquitetura (montada aos poucos)

```
              Windows 11 (host)
                     │
   VirtualBox Host-Only (rede isolada do laboratório)
   ┌──────────────┬──────────────┬──────────────┐
 Ubuntu Server   Windows 11      Kali Linux
 + Wazuh (SIEM)  + Sysmon        (atacante)
                 + agente Wazuh
```

| Máquina | Papel | Entra na semana |
|---|---|---|
| Ubuntu Server | Servidor do SIEM Wazuh | 3 (Wazuh na 9) |
| Windows 11 (avaliação) | Endpoint monitorado, com Sysmon e agente | 5 |
| Kali Linux | Gera ataques para testar as detecções | já existe |

## 🗺️ Fases

| Semanas | Fase | Entrega | Status |
|---|---|---|---|
| 0 | Preparação | Contas, 2FA e este repositório | ✅ |
| 1–4 | Redes e Linux | Análise de tráfego e de logs de login no Linux | ⏳ |
| 5–8 | Windows e logs | Eventos 4624/4625 e telemetria com Sysmon | ⏳ |
| 9–16 | SOC na prática | Wazuh funcionando, detecções mapeadas no MITRE ATT&CK e relatório de incidente | ⏳ |
| 17–24 | Protegendo um SaaS real | Hardening, WAF, gestão de vulnerabilidades e playbook de resposta | ⏳ |

## 🗂️ Organização

```
blue-team-lab/
├── _modelos/        # modelos em branco (nota semanal, relatório de incidente)
├── notas/           # uma nota de 5 linhas por sessão: semana-XX.md
├── deteccoes/       # regras e testes de detecção do Wazuh
├── incidentes/      # relatórios de alertas e incidentes simulados
└── img/             # prints (sem dados sensíveis)
```

## 🧰 Ferramentas

Wazuh · Sysmon · Event Viewer · Wireshark · MITRE ATT&CK · VirusTotal · AbuseIPDB · OWASP ZAP

## ⚖️ Aviso

Todos os ataques usados para testar detecções foram feitos no meu laboratório isolado ou em plataformas que autorizam a prática. Nenhum dado real de terceiros, IP interno ou chave é publicado aqui.
