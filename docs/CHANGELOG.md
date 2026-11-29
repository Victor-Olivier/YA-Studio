# CHANGELOG — YA Studio
## v0.1.0-alpha — 29/11/2026
**Implementado:** cabeçalho (logotipo textual, créditos demo, perfil); tela inicial "Grandes imagens. Grandes negócios."; upload com pré-visualização local; 4 estilos (Estúdio, Ambientado, Criativo, Publicitário); navegação inferior funcional (Início, Criar, Galeria, Minha marca, Conta); layout responsivo; acessibilidade básica (rótulos, foco, aria).
**Simulado/demonstrativo (identificado na tela):** saldo de 120 créditos; galeria com quadros reservados; conta "Visitante"; botão "Gerar" desativado.
**Tecnologias:** HTML, CSS, JavaScript, React 18.3.1 (via cdnjs). Ícones: SVG próprios no estilo Lucide (ISC), embutidos, sem biblioteca externa.
**Dependências:** react e react-dom 18.3.1 (MIT) — ver LICENSES.md.
**Decisões:** arquivo único sem compilador (React.createElement), compatível com o ambiente de publicação; fotos tratadas só no navegador (URL local temporária), sem envio; dados da marca só em memória.
**Limitações:** sem IA, login, pagamentos, banco de dados ou persistência; Minha marca perde dados ao recarregar; antes/depois e download não implementados.
**Pendências:** antes/depois, download, persistência (Supabase), demais documentos da estrutura, textos legais (validar com advogado), logotipo definitivo e registro de marca (INPI).
**Testes realizados:** nenhum teste automatizado; apenas revisão manual do código. Testar no celular e no computador: upload, troca de estilo e todas as abas.
**Próxima etapa recomendada (aguarda sua aprovação):** v0.2.0 — antes/depois, download e salvamento local da marca.

## Consolidação da v0.1.0-alpha — 29/11/2026 (somente documentação, sem alteração de código)
- Criados: README.md, docs/TESTS.md, src/index.html (cópia idêntica de ya-studio-v0.1.0-alpha.html); ampliado docs/LICENSES.md.
- Código da interface inalterado.
- SHA-256 de src/index.html: 5bd6e89d80c4f290b754593e1ba66308522ea516666d4f7e04c2dffbda89934b
- Pacote: YA-STUDIO-v0.1.0-alpha.zip
