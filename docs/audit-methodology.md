# Metodologia de Auditoria — IAM Operational Cycle Toolkit

Descreve o processo de auditoria de acessos suportado pelo ciclo operacional deste toolkit.

---

## Etapas

### 1. Intake de evidência

Exportar os 4 datasets do Microsoft Entra ID antes de iniciar:

| Dataset | Origem recomendada |
|---|---|
| users | Portal Entra → Usuários → Exportar / `Get-MgUser` |
| groups | Portal → Grupos → Membros / `Get-MgGroupMember` |
| roles | Portal → Funções e Administradores / `Get-MgDirectoryRole` |
| signins | Portal → Sign-ins / `Get-MgAuditLogSignIn` |

Registrar data, hora, método e responsável pela coleta. Esses metadados são obrigatórios no manifesto técnico.

### 2. Validação da evidência

Antes de analisar acessos, verificar qualidade dos datasets (regras IAM-R001 a R003, R014):
- Colunas obrigatórias presentes
- UPNs com formato válido
- Ausência de duplicidades por UPN
- Referências cruzadas consistentes entre datasets

Achados de qualidade de evidência devem ser resolvidos antes de qualquer conclusão formal sobre acessos.

### 3. Análise e classificação de risco

Correlacionar os 4 datasets por UPN e aplicar as 18 regras de auditoria. Severidades: `Critical > High > Medium > Low`.

Severidades condicionais (IAM-R007) consideram contexto — MFA ativo e atividade recente podem reduzir a classificação, admitindo exceção JIT/PIM documentada.

### 4. Decisão de recertificação

Para cada achado, o revisor registra uma decisão:

| Decisão | Significado |
|---|---|
| Manter | Acesso justificado e mantido |
| Remover | Acesso revogado — ação corretiva |
| Exceção | Risco aceito formalmente com aprovador, justificativa e prazo |

Exceções devem ter aprovador nomeado e data de reavaliação. Usar o Exception Tracker para controle separado.

### 5. Registro de evidência

Consolidar manifesto técnico (com hashes SHA-256) e decisões de recertificação no Evidence Register. O registro JSON resultante é o artefato principal de rastreabilidade do ciclo — ISO 5.33.

### 6. Saída auditável

O Report Builder consolida todos os artefatos do ciclo em relatório executivo (para gestão) e técnico (para auditoria e arquivo).

---

## Premissas e limitações

Os resultados dependem da qualidade e completude da extração. Ver seção de premissas dentro de cada ferramenta.

*Conteúdo educacional. Não substitui consultoria técnica especializada.*
