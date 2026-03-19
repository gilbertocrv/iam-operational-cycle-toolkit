# Modelo de Evidência — IAM Operational Cycle Toolkit

Define como cada artefato do ciclo é tratado como evidência auditável no contexto do controle ISO/IEC 27001:2022 — 5.33 (Protection of Records).

---

## Princípios

**Integridade:** hashes SHA-256 calculados localmente via Web Crypto API para cada dataset carregado. Registrados no manifesto técnico e no relatório exportado.

**Rastreabilidade:** cada etapa do ciclo produz artefatos que referenciam os anteriores — do CSV bruto ao relatório final, é possível reconstruir toda a cadeia de custódia.

**Localidade:** todo o processamento ocorre no navegador. Nenhum dado é transmitido a servidores externos.

---

## Artefatos por etapa

| Etapa | Ferramenta | Artefatos produzidos |
|---|---|---|
| Análise | Entra Access Audit Analyzer | `findings.csv`, `manifest.json`, `report.html` |
| Decisão | Access Recertification Helper | `decisions.csv`, `decisions.json`, `ata.html` |
| Registro | Evidence Register | `register.json`, `index.csv`, `ficha.html` |
| Saída | Report Builder | `report.html`, `report.json`, `summary.txt` |
| Exceções | Exception Tracker | `exceptions.csv`, `exceptions.json` |

---

## Campos do manifesto técnico

O manifesto JSON exportado pelo Entra Access Audit Analyzer é o principal artefato de integridade do ciclo:

```json
{
  "tool": "Entra Access Audit Analyzer",
  "version": "4.0.0",
  "executedAt": "ISO 8601",
  "tenant": "contoso.onmicrosoft.com",
  "extractionDate": "YYYY-MM-DD",
  "collectedBy": "nome do analista",
  "sourceMethod": "Graph PowerShell / Portal CSV",
  "config": { "inactiveDays": 90, "guestDays": 60, ... },
  "datasets": {
    "users":   { "file": "users.csv",   "rows": N, "hash": "sha256..." },
    "groups":  { "file": "groups.csv",  "rows": N, "hash": "sha256..." },
    "roles":   { "file": "roles.csv",   "rows": N, "hash": "sha256..." },
    "signins": { "file": "signins.csv", "rows": N, "hash": "sha256..." }
  },
  "totalFindings": N,
  "findingsBySeverity": { "Critical": N, "High": N, "Medium": N, "Low": N },
  "findings": [ ... ]
}
```

---

## Retenção recomendada

Para uso em contexto de estudo e portfólio, guardar pelo menos:
- Manifesto JSON de cada ciclo
- Registro de evidência JSON
- Ata de recertificação HTML

Para uso em ambiente real, aplicar política de retenção conforme requisitos regulatórios aplicáveis (SOX, LGPD, ISO 27001).

*Conteúdo educacional. Não substitui consultoria técnica especializada.*
