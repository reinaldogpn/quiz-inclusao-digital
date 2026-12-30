# Quiz de Inclusão Digital

Quiz gratuito sobre segurança e cidadania na internet, feito para idosos, crianças e adolescentes com pouco acesso à educação digital.

**Acesse:** https://reinaldogpn.github.io/quiz-inclusao-digital/

## Sobre o projeto

Projeto da Atividade Extensionista III (Tecnologia Aplicada à Inclusão Digital – Análise), do Bacharelado em Sistemas de Informação da UNINTER.

## Temas

| Tema | Conteúdo |
|---|---|
| Senhas e contas | Como proteger o celular e as contas |
| Golpes na internet | Pix, WhatsApp, links e falsas promoções |
| Notícias falsas | Como checar antes de compartilhar |
| Respeito e privacidade | Direitos, deveres e convivência na rede |

São 20 perguntas, 5 por tema. A opção "Um pouco de tudo" sorteia 8, duas de cada tema.

## Recursos

- Explicação imediata após cada resposta
- Leitura em voz alta, se o navegador oferecer suporte
- Ajuste do tamanho da letra e modo de alto contraste
- Tela adaptada a celular, tablet e computador
- Área do responsável, com resumo dos resultados e planilha CSV

## Como usar

Acesse o link acima ou baixe o `index.html` e abra no navegador. O arquivo baixado funciona sem internet.

## Privacidade

O quiz não pede nome, telefone ou documento. A idade é opcional e informada por faixa. Os resultados ficam salvos apenas no navegador do aparelho usado e podem ser apagados na Área do responsável.

## Testes

São 16 casos de teste automatizados. Com o Python instalado, execute na pasta do projeto:

```bash
python -m http.server 8080
```

Depois, abra http://localhost:8080/testes.html.

## Como editar as perguntas

As perguntas ficam em `BANCO`, no `index.html`:

```js
{ id: "S1", texto: "Pergunta",
  opcoes: ["Opção correta", "Opção errada", "Opção errada"],
  porque: "Explicação mostrada após a resposta." }
```

A primeira opção é sempre a correta; a ordem é embaralhada na tela. Os testes esperam 20 perguntas com 3 opções cada, então ajuste o `testes.html` se mudar essas quantidades.

## Tecnologias

HTML, CSS e JavaScript, sem bibliotecas externas.

## Estrutura

```
index.html    quiz completo
testes.html   testes automatizados
```

## Autor

Reinaldo Gonçalves Pereira Neto
