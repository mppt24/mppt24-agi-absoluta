# Arquivo visual · mppt24-agi-absoluta

Aplicação Flask com interface, funções locais e testes.

**Estado:** Protótipo de chat local.

## Infográfico do protótipo de chat local

[![Infográfico do protótipo de chat local](infografico.png)](infografico.png)

Apresentação das funções de calculadora, conversão e respostas por temas.

## Infográfico do guia

[![Infográfico do guia](guia-visual.png)](guia-visual.png)

Resumo visual do âmbito do repositório e dos primeiros passos de leitura.

## Como funciona o chat

```mermaid
flowchart TD
    Browser["Escreves uma mensagem no navegador"] --> Flask["A aplicação recebe o pedido"]
    Flask --> Escolha{"Que tipo de mensagem é?"}
    Escolha -->|Comando reconhecido| Funcao["Calculadora, conversor ou outra função local"]
    Escolha -->|Pergunta por tema| Temas["Consulta respostas predefinidas"]
    Funcao --> Resultado["Resposta no navegador"]
    Temas --> Resultado
```

O navegador envia a mensagem à aplicação Flask. A aplicação reconhece comandos como `calcular` e `converter`, ou procura uma resposta local por tema. Se não encontrar uma resposta para o tema, o chat indica-o. A calculadora e o conversor funcionam sem chaves de API.

**Como confirmar:** no chat, escreve `calcular sqrt(16)`. O resultado esperado é `4.0`. Os [primeiros passos](../README.md#experimentar) explicam como abrir a interface.

## Mapa do repositório

[![Mapa de navegação com os pontos de entrada descritos a seguir.](mapa-do-repositorio.png)](mapa-do-repositorio.png)

Diagrama editorial preparado a partir dos ficheiros versionados. As ligações a seguir reproduzem o percurso em texto.

- [Interface](../templates/index.html) · Página do chat.
- [Aplicação](../main.py) · Servidor web e rotas.
- [Verificação](../run_tests.py) · Execução dos testes.

[Voltar ao guia](../GUIA.md) · [Apresentação do repositório](../README.md)
