# YA Studio

**Versão atual: v0.1.0-alpha (protótipo visual)**

## Objetivo
Plataforma brasileira de marketing visual com inteligência artificial: o empreendedor envia fotos amadoras de produtos e, no futuro, as transforma em fotografias profissionais e materiais publicitários, sem precisar escrever prompts nem entender de fotografia. **Esta versão é apenas um protótipo visual: ainda não há inteligência artificial.**

## Tecnologias
HTML, CSS e JavaScript em um único arquivo, com React 18.3.1 (carregado da internet pelo site cdnjs.cloudflare.com). Ícones em SVG embutidos no código. Nenhuma fonte, imagem ou biblioteca extra.

## Estrutura dos arquivos
```
YA-STUDIO/
├── src/
│   ├── index.html      ← o aplicativo inteiro (é este que se abre)
│   └── ya-studio-v0.1.0-alpha.html  ← cópia idêntica, nome original
├── docs/
│   ├── CHANGELOG.md    ← histórico de alterações
│   ├── LICENSES.md     ← licenças e origem dos recursos
│   └── TESTS.md        ← checklist de testes manuais
├── CLAUDE.md           ← instruções permanentes do projeto
└── README.md           ← este arquivo
```

## Como abrir fora do Claude (sem saber programar)
1. Descompacte o arquivo ZIP (no computador: botão direito → "Extrair tudo").
2. Abra a pasta `src`.
3. Dê dois cliques em `index.html`. Ele abre no navegador (Chrome, Edge, Firefox ou Safari).
4. **É necessário estar conectado à internet**, pois o React é baixado ao abrir. Sem internet, a tela fica em branco.
5. No celular: envie o arquivo para o aparelho (e-mail, Drive, WhatsApp) e abra com o navegador. Em alguns celulares, abrir arquivo HTML direto não funciona bem; nesse caso, use o computador.

## Dependências externas
- React e React-DOM 18.3.1, carregados de `https://cdnjs.cloudflare.com` (exige internet).
- Nenhuma outra. Nenhuma chave de API, conta ou serviço pago.

## Funcionalidades implementadas
Cabeçalho com logotipo textual; tela inicial com a chamada "Grandes imagens. Grandes negócios."; envio de foto com pré-visualização local (a foto não sai do aparelho); quatro cards de estilo (Estúdio, Ambientado, Criativo, Publicitário); navegação inferior entre Início, Criar, Galeria, Minha marca e Conta; layout para celular e computador.

## Funcionalidades demonstrativas (não são reais)
Saldo de 120 créditos; quadros da galeria (espaços reservados, não são imagens de IA); conta "Visitante"; plano "Gratuito"; botão "Gerar imagem" (desativado); tela Minha marca (os dados somem ao recarregar).

## Limitações conhecidas
Sem IA, login, pagamento, banco de dados ou salvamento; sem comparação antes/depois e sem download; arquivos que não sejam imagem são ignorados sem aviso na tela; não funciona sem internet; não foi testado em navegadores reais (ver docs/TESTS.md).

## Backup e restauração
**Backup:** guarde o ZIP `YA-STUDIO-v0.1.0-alpha.zip` em pelo menos dois lugares (por exemplo, Google Drive e um pendrive ou HD externo). Não renomeie nem edite o ZIP original. Se quiser, anote o código de verificação (SHA-256) informado no CHANGELOG para provar, no futuro, que o arquivo não foi alterado.
**Restauração:** copie o ZIP para o computador, extraia e abra `src/index.html`. Para continuar o desenvolvimento no Claude, envie o conteúdo de `CLAUDE.md` e do `src/index.html` em uma nova conversa e peça para seguir a partir da v0.1.0-alpha.
