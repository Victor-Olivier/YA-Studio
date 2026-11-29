# CLAUDE.md — Instruções permanentes do YA Studio
Projeto: plataforma SaaS brasileira de marketing visual com IA (fotos amadoras de produtos → fotos profissionais). Responsável: pessoa sem conhecimento avançado de programação — explique tudo com clareza e nunca presuma conhecimento técnico.
## Regras
- Português brasileiro na interface e na documentação.
- Foco em baixo custo, segurança, qualidade, acessibilidade e responsividade (mobile-first).
- Economize tokens: não reescreva arquivos inteiros sem necessidade; use edições pontuais.
- Código modular; preserve funcionalidades existentes; registre alterações em docs/CHANGELOG.md.
- Nunca exponha chaves de API no frontend. Não solicite chaves nem contrate serviços pagos sem aprovação.
- Sem dependências desnecessárias; registre cada uma (e a licença) em docs/LICENSES.md.
- Independência de fornecedores de IA (camada de serviços abstrata). Preparar integração futura com Supabase.
- LGPD desde a concepção. Nunca afirmar conformidade jurídica sem validação profissional.
- Nunca apresentar resultados simulados como resultados reais de IA; identificar dados demonstrativos.
- Não copiar marcas, logotipos ou interfaces de terceiros.
- NÃO avançar de etapa sem aprovação expressa da responsável.
## Identidade visual
Fundo #101014 · secundário #1A1A22 · roxo #8052DF · roxo claro #B59AFF · texto #FFFFFF · texto secundário #A1A1AA. Premium, minimalista, cantos arredondados, animações suaves.
## Estrutura de documentação (criar progressivamente)
docs/: PROJECT, REQUIREMENTS, ARCHITECTURE, CHANGELOG, ROADMAP, DECISIONS, SECURITY, LGPD, COSTS, LICENSES, API, TESTS (.md) · legal/: TERMS, PRIVACY, OWNERSHIP (.md) · src/: components, pages, services, styles · README.md · CLAUDE.md
## Ao concluir cada etapa, registrar
Versão · funcionalidades implementadas e simuladas · tecnologias · dependências · decisões · limitações · pendências · testes · próxima etapa.
