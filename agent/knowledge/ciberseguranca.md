# Base de Conhecimento: Cibersegurança e AppSec

## OWASP Top 10 & Vulnerabilidades Críticas
- **Injection (SQL Injection - CWE-89):** Ocorre quando entradas não confiáveis do usuário são concatenadas diretamente em comandos SQL. Mitigação obrigatória: **Consultas Parametrizadas (Prepared Statements)** e ORMs seguros.
- **Broken Authentication:** Falhas em controle de sessão, senhas sem hash forte (usar bcrypt/Argon2) ou ausência de MFA e rate limiting.
- **Sensitive Data Exposure:** Armazenamento ou tráfego de credenciais em texto claro sem criptografia (TLS/HTTPS).

## Fluxo Profissional de Análise de Vulnerabilidades
1. **Identificação (Triage):** Localizar a entrada do usuário (Source) e o ponto crítico de execução (Sink).
2. **Classificação:** Mapear para OWASP Top 10 e CWE, definindo severidade (Crítica, Alta, Média, Baixa).
3. **Prova de Conceito Ética (PoC):** Demonstrar o impacto lógico sem causar danos.
4. **Remediação e Validação:** Aplicar correção estrutural e testar novamente para garantir que o vetor foi neutralizado.
