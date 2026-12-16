# Perguntas para definir a tech stack — Projeto RÉLÉVÉ

Contexto: o protótipo partilhado (`index1_2.html`) já mostra bastante ambição — gestão multi-escola, múltiplos perfis (administração, direção, professoras, fisioterapeutas, alunos), eventos clínicos com meios complementares de diagnóstico (MCD), presenças/aulas, boletim clínico, calendário e uma componente de investigação/relatórios. É um sistema de vigilância epidemiológica com dados de saúde de menores, não apenas uma "ferramenta de registo" simples — por isso há perguntas críticas antes de escolher a stack.

---

## 1. Dados e privacidade (a área mais crítica)

- Os dados de saúde recolhidos (lesões, diagnósticos, dor, MCDs) vão ser tratados como **dados de categoria especial ao abrigo do RGPD**?
- Já está definido quem é o responsável pelo tratamento dos dados (as escolas? uma entidade de investigação? uma universidade?)?
- Vai haver consentimento informado dos encarregados de educação, já que os alunos no mock são menores? Precisam de um fluxo de consentimento digital integrado na aplicação?
- Os dados vão ser usados para investigação académica (publicações, estatísticas)? Isso implica anonimização ou pseudonimização em algum momento do pipeline?
- Quanto tempo os dados devem ser retidos? Há requisito de auditoria (registo de quem alterou o quê e quando)?
- Os dados ficam alojados em servidores em Portugal/UE? Há alguma exigência institucional sobre onde os dados podem estar armazenados?

## 2. Escala e utilizadores

- Quantas escolas, turmas e alunos esperam ter no arranque vs. a médio prazo (dezenas ou centenas)?
- Quantos utilizadores concorrentes esperam (ex. várias professoras a registar presenças ao mesmo tempo)?
- É um produto para uma organização só, ou pensam disponibilizar/vender a várias escolas de dança como um SaaS?

## 3. Plataforma e acesso

- Web only, ou também precisam de app mobile (nativa) para pais/alunos preencherem questionários em qualquer lado?
- Precisa de funcionar **offline** (ex. professora a registar presenças num estúdio sem boa rede) com sincronização posterior?
- Que dispositivos vão realmente usar no dia-a-dia — computador no secretariado, tablet, telemóvel pessoal?

## 4. Equipa e manutenção

- Quem vai desenvolver isto — tu sozinho, uma equipa, ou vão contratar/subcontratar depois?
- Há orçamento definido, e é para um MVP de pagamento único ou para manutenção contínua (SaaS com custos recorrentes de hosting)?
- Quem vai manter o sistema depois de lançado (o teu amigo, uma equipa técnica da escola, terceiros)?

## 5. Prazo e âmbito do MVP

- O protótipo já cobre praticamente tudo (eventos clínicos, aulas, boletim, calendário, administração). O que é realmente essencial na v1 vs. "bom ter depois"?
- Há uma data-limite (ex. início de um estudo, ano letivo, financiamento a expirar)?

## 6. Integrações e ecossistema

- As escolas já usam algum sistema de gestão escolar (portal, ERP) com o qual isto precisa de comunicar?
- Precisam de exportar dados para ferramentas de análise estatística (SPSS, R, Excel) para a parte de investigação?
- Vai haver notificações (email/SMS) — ex. avisar pais quando um aluno passa a "não participa"?

## 7. Autenticação e permissões

- Como vai ser feito o login real (o mock simula com um dropdown) — email/password, SSO, ligação a um sistema já existente da escola?
- Os perfis e permissões do mock (5 papéis com âmbitos de escola/turma) representam bem a realidade, ou há mais casos (ex. um pai a ver apenas os dados do próprio filho)?
