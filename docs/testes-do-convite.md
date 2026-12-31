# Testes manuais do convite e do painel

Use uma cópia conectada ao Firebase de teste e dados fictícios. As instruções de configuração estão no [README](../README.md).

## Confirmação sem nome

No convite, tente confirmar a presença digitando apenas espaços.

**Resultado esperado.** Um aviso pede o nome. A lista de convidados continua com a mesma quantidade de registros.

## Nome composto no convite

Confirme a presença como Ana Lima e observe a lista pública em outra aba.

**Resultado esperado.** O cartão público exibe Ana. O painel do anfitrião mantém o nome completo.

## Estado após confirmação manual

Confirme uma presença por nome e tente repetir o envio sem recarregar a página.

**Resultado esperado.** O campo de nome e os botões de confirmação ficam desativados após o primeiro envio bem-sucedido.

## Inclusão de item antes da presença

Em uma sessão nova, sem login nem confirmação local, tente adicionar Suco à lista.

**Resultado esperado.** O convite solicita a confirmação de presença. O item não aparece no painel.

## Item em branco

Confirme uma presença e tente incluir um item contendo apenas espaços.

**Resultado esperado.** O formulário pede que a pessoa informe o que vai levar e não cria um registro.

## Autoria de um item

Confirme como Ana Lima e inclua Bolo de cenoura. Abra a lista em outra aba.

**Resultado esperado.** O item aparece com Ana como responsável e o campo de entrada fica vazio depois da gravação.

## Ordem da lista do piquenique

Com uma presença confirmada, inclua Suco e, depois, Sanduíches. Confira a lista pública.

**Resultado esperado.** Sanduíches aparece acima de Suco, com o responsável ao lado de cada entrada.

## Mensagem anônima

Em uma sessão nova, marque o envio anônimo e envie um recado fictício. Consulte o registro no Firestore de teste.

**Resultado esperado.** O registro contém o texto e o remetente Anônimo. Após o envio, o campo é limpo e a opção de anonimato volta a ficar desmarcada.

## Mensagem vazia

Marque o envio anônimo e tente enviar somente espaços.

**Resultado esperado.** O convite pede uma mensagem antes de enviar. O total de documentos na coleção de mensagens permanece igual.

## Mensagem assinada sem confirmação

Em uma sessão sem nome local e sem login, tente enviar um recado com o anonimato desmarcado.

**Resultado esperado.** O convite orienta a confirmar a presença ou escolher o envio anônimo. O texto permanece disponível para correção.

## Nome completo na mensagem

Confirme como Ana Lima e envie um recado assinado. Confira o documento criado na coleção de mensagens.

**Resultado esperado.** O campo de remetente contém Ana Lima e o texto do recado está associado ao mesmo documento.

## Cancelamento de exclusão de convidado

No painel, selecione um convidado fictício, solicite a exclusão e cancele na caixa de confirmação.

**Resultado esperado.** A pessoa permanece na lista do painel e no convite aberto em outra aba.

## Edição do nome de um item

No painel, altere um item de Suco para Suco de uva. Acrescente espaços antes e depois do novo nome.

**Resultado esperado.** As duas páginas passam a exibir Suco de uva, sem os espaços extras. O responsável pelo item permanece o mesmo.

## Cancelamento de edição de item

Abra a edição de um item existente no painel e cancele a caixa de texto.

**Resultado esperado.** A lista conserva o nome original após o cancelamento e após recarregar a página.

## Exclusão de item sincronizada

Em um evento de teste, adicione um item descartável. Abra o convite em outra aba e confirme a exclusão pelo painel.

**Resultado esperado.** A entrada desaparece das duas listas. Os demais itens continuam visíveis.

## Cópia da lista de convidados

Adicione duas pessoas fictícias, copie a lista pelo painel e cole o conteúdo em um editor de texto.

**Resultado esperado.** O texto contém o título da lista e uma linha por convidado. Confira os nomes completos.

## Cópia de itens com responsável

Adicione itens sob dois nomes fictícios, copie a lista de itens pelo painel e cole em um editor.

**Resultado esperado.** Cada linha relaciona o item com quem vai levá-lo, preservando os pares vistos no painel.

## Cópia da cápsula do tempo

Com a cápsula aberta no painel do evento de teste, copie dois recados conhecidos e cole em um editor.

**Resultado esperado.** Cada bloco contém o remetente e a mensagem correspondente, com um separador entre os blocos.
