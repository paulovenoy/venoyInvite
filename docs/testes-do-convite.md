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
