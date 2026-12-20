---
name: analise-vulnerabilidades
description: Conduz uma análise técnica estruturada de vulnerabilidades em código-fonte (como SQL Injection), explicando o risco, o impacto e aplicando a correção segura com consultas parametrizadas.
---

# 🧩 Skill: Análise de Vulnerabilidades

## Quando usar esta skill
Ative esta skill sempre que o usuário enviar um trecho de código (como rotas de login, consultas a banco de dados ou APIs) pedindo revisão de segurança, análise de vulnerabilidades ou correção de falhas como **SQL Injection**.

## Passo a Passo da Análise

### 1. Diagnóstico Técnico
- Identifique a vulnerabilidade exata (ex: **SQL Injection - CWE-89 / OWASP A03:2021**).
- Aponte a linha exata onde dados externos entram na query sem sanitização ou parametrização.
- Classifique a severidade (**Crítica**, **Alta**, **Média** ou **Baixa**).

### 2. Análise de Impacto (Visão Ofensiva Ética)
- Explique o que aconteceria se um atacante enviasse payloads clássicos (como `' OR '1'='1' --`) no formulário de login:
  - Bypass de autenticação (acesso sem senha válida);
  - Extração não autorizada de dados sensíveis;
  - Comprometimento da integridade do banco de dados.

### 3. Remediação Segura (Visão Defensiva)
- Reescreva o código substituindo a concatenação de strings por **Consultas Parametrizadas (*Prepared Statements*)**, separando a estrutura do comando SQL dos dados fornecidos pelo usuário.
- Adicione recomendações complementares (uso de hash seguro para senhas como `bcrypt`, mensagens de erro genéricas e princípio do menor privilégio no usuário do banco).

### 4. Validação
- Peça para o usuário testar o código corrigido com a mesma entrada maliciosa para comprovar que o sistema agora trata o payload apenas como texto literal, bloqueando a injeção.
