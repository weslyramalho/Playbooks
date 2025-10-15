# Playbook 5 — Ransomware / Criptografia de Dados (T1486)

## Identificação
- **Categoria:** Extorsão / ataque de disponibilidade
- **Tática ATT&CK:** Impact / Exfiltration (em campanhas modernas)
- **Técnica:** T1486 (Data Encrypted for Impact)
- **Severidade:** Crítica
- **Impacto:** Disponibilidade, integridade, confidencialidade (especialmente quando há exfiltração)

---

## Detecção / Análise
- **Gatilhos:** alertas EDR de criptografia em massa; criação de arquivos com extensões típicas de ransomware; processos com comportamento de criptografia; leituras/gravações intensas de disco; notificações de backup falhando.
- **Logs essenciais:** logs de sistema, EDR/agent endpoint, logs de backup e storage, logs de rede para detecção de beaconing/C2 e possíveis exfiltrações.
- **Análise forense:** mapear cadeia de ataque (kill chain), identificar ponto de entrada, mecanismos de persistência, payloads utilizados e evidências de exfiltração.
- **Investigação adicional:** localizar host inicial, avaliar movimento lateral, verificar compromissos em pontos de backup e repositórios de dados.

---

## Contenção
- Isolar imediatamente hosts infectados da rede (NAC, VLAN isolation).
- Desabilitar credenciais usadas e revogar sessões ativas; rotacionar credenciais de serviços críticos.
- Bloquear comunicação de rede associada ao C2 e servidores de criptografia (IP/domain blocklists, IDS rules).
- Suspender tarefas automáticas de backup em hosts infectados para evitar contaminação de backups.

---

## Erradicação / Recuperação
- Restaurar sistemas de backups imutáveis e limpos (offsite ou WORM/immutability storage) prioritariamente.
- Reimagerar hosts comprometidos; garantir que não existam backdoors residuais.
- Alterar credenciais e segredos do ambiente após limpeza completa; revisar chaves em vaults e pipelines.
- Monitorar hosts restaurados e ambientes críticos para sinais de reincidência (deteção reforçada por 30 dias ou mais).

---

## Comunicação / Escalonamento
- Notificar liderança executiva, comunicação, jurídico e compliance imediatamente.
- Preparar comunicações para clientes e reguladores conforme requisitos legais (LGPD, GDPR, setor específico).
- Se houver exfiltração ou extorsão dupla, envolver especialistas forenses externos e, se necessário, negociação de incidentes/consultores legais.

---

## Lições Aprendidas
- Validar e testar backups regularmente; verificar integridade e processos de restauração.
- Implementar segregação de rede entre backups e ambientes de produção (air gap, microsegmentação).
- Fortalecer detecção precoce: EDR eficaz, Network Detection (NDR), NAC e proteção de endpoints.
- Revisar e testar playbooks de recuperação e conduzir exercícios de ransomware (tabletop e hands-on).

---

## Mapeamento / Controles Sugeridos
- **ATT&CK:** T1486
- **CIS Controls:** 3 (Data Protection & Backup), 4 (Vulnerability Management), 10 (Malware Defenses), 17 (Incident Response & Recovery)
- **ISO/IEC 27002:** controles de continuidade e gestão de backups, gestão de incidentes, segregação de redes críticas

---

### Fluxogramas de Decisão e Resposta (Mermaid)
```mermaid
flowchart TD
  start([Alerta: comportamento de criptografia em massa])
  start --> identify{Host isolado?}
  identify -- Não --> isolate[Isolar host s imediatamente]
  identify -- Sim --> check_backups[Verificar integridade e disponibilidade dos backups]
  isolate --> disable_creds[Desabilitar credenciais e revogar sessões]
  disable_creds --> block_c2[Bloquear C2 / Domínios / IPs]
  check_backups --> backups_ok{Backups imutáveis disponíveis e íntegros?}
  backups_ok -- Sim --> restore[Restaurar a partir de backups limpos]
  backups_ok -- Não --> escalate[Escalonar para gestão de crise e especialistas forenses]
  restore --> reimage[Reimagerar hosts infectados e validar]
  reimage --> rotate_creds[Rotacionar credenciais e segredos]
  rotate_creds --> monitor[Monitoramento reforçado 30 dias]
  escalate --> external_help[Contratar especialistas forenses / negociar / jurídico]
  external_help --> monitor
  monitor --> lessons([Relatório final e lições aprendidas])
```

```mermaid
flowchart LR
  backup[Backups e storage] --> snapshot[Verificar snapshots imutáveis]
  snapshot --> restore2[Planejar fluxo de restauração por criticidade]
  restore2 --> validate[Validação pós-restauração]
  validate --> done([Encerramento])
```

> **Observações:**
> - Priorize restauração de serviços críticos (AD, DNS, serviços de autenticação) antes de restauração de aplicações menos críticas.
> - Garanta isolamento de backups durante o incidente para evitar que restore seja comprometido.
> - Mantenha um canal seguro com liderança para decisões rápidas sobre comunicação externa e possíveis pagamentos (se aplicável).