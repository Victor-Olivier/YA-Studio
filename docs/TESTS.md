# TESTS — YA Studio v0.1.0-alpha
**Status geral: NENHUM teste foi executado em navegador ou aparelho real.** Todos os itens abaixo estão pendentes. Marque `[x]` somente depois de realizar o teste, anotando data, aparelho e navegador.

Legenda: `[ ]` não executado · `[x]` aprovado · `[!]` falhou (descreva o problema)

## Abertura
- [ ] Computador: abrir `src/index.html` com internet; a tela aparece com logotipo e "Grandes imagens. Grandes negócios."
- [ ] Computador sem internet: confirmar que a tela fica em branco (comportamento esperado, ver README)
- [ ] Android (Chrome): abrir o link do Artifact publicado
- [ ] iOS (Safari): abrir o link do Artifact publicado
- [ ] Android/iOS: abrir o arquivo `index.html` diretamente (pode não funcionar; anotar resultado)

## Responsividade
- [ ] Celular em pé: nada cortado, sem rolagem lateral, menu inferior visível e sem sobrepor o conteúdo
- [ ] Celular deitado
- [ ] Tablet
- [ ] Computador: estilos em 4 colunas; conteúdo centralizado
- [ ] Redimensionar a janela do navegador de larga a estreita

## Navegação
- [ ] Início, Criar, Galeria, Minha marca e Conta abrem a tela correta
- [ ] A aba atual aparece destacada em roxo claro
- [ ] Ícone de perfil (topo) leva a Conta
- [ ] Botão "Continuar" (Início) leva a Criar
- [ ] Ao trocar de tela, a página volta ao topo

## Upload e pré-visualização
- [ ] Escolher foto JPG; a pré-visualização aparece com nome e tamanho
- [ ] Escolher foto PNG
- [ ] Foto grande (mais de 10 MB): confirmar que carrega
- [ ] "Remover foto" volta à área de envio
- [ ] Trocar de aba: a foto continua selecionada
- [ ] Celular: escolher da galeria e tirar foto com a câmera

## Estilos
- [ ] Tocar em cada um dos quatro estilos: o selecionado fica com borda roxa
- [ ] A seleção permanece ao trocar de aba
- [ ] Criar: o resumo mostra a foto e o estilo escolhidos

## Botões
- [ ] "Gerar imagem" está desativado e não faz nada
- [ ] Todos os botões respondem ao toque/clique
- [ ] Teclado: navegar com Tab; o foco fica visível

## Minha marca
- [ ] Digitar nome, escolher cor e tom: a prévia colorida atualiza

## Recarregamento
- [ ] Recarregar a página: volta ao Início; foto, estilo e dados da marca são perdidos (comportamento esperado nesta versão)

## Arquivos inválidos
- [ ] Escolher PDF ou documento: comportamento esperado atual é ser ignorado, sem mensagem de erro (limitação conhecida)
- [ ] Escolher arquivo `.txt` renomeado para `.jpg`: anotar o que acontece
- [ ] Cancelar a escolha de arquivo: nada quebra

## Identificação de dados demonstrativos
- [ ] Créditos (selo DEMO), Galeria, Conta e Minha marca exibem avisos claros de que são demonstrativos

## Registro de execução
| Data | Testador | Aparelho/Navegador | Itens testados | Resultado |
|---|---|---|---|---|
| | | | | |
