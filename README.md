# Formulário com validação em JavaScript

Uma página de cadastro criada como exercício de HTML, CSS e JavaScript. O projeto foi desenvolvido acompanhando um vídeo tutorial de **Felipe Rocha**, do **FullStack Club**.

## O que o formulário faz

Ao clicar em **Enviar**, o JavaScript verifica os quatro campos:

| Campo                | Regra                                         |
| -------------------- | --------------------------------------------- |
| Nome de usuário      | Não pode estar vazio                          |
| Email                | Deve estar preenchido e ter um formato válido |
| Senha                | Deve ter pelo menos 7 caracteres              |
| Confirmação de senha | Deve ser igual à senha                        |

Cada campo recebe uma indicação visual de sucesso ou uma mensagem de erro. Quando todos estão válidos, o projeto registra uma mensagem no console do navegador.

> Este é um projeto de prática. O formulário não cria contas nem envia informações para um servidor.

## Como usar

1. Abra `index.html` no navegador.
2. Preencha os campos e clique em **Enviar**.
3. Corrija os campos sinalizados, se necessário.

Não há instalação ou configuração inicial. A fonte Poppins e os ícones Font Awesome dependem de conexão com a internet para carregar.

## Arquivos do projeto

```text
index.html   Estrutura do formulário
styles.css   Aparência da página e dos estados de validação
scripts.js   Verificação dos campos e mensagens
```

## Créditos

Projeto desenvolvido a partir de um vídeo tutorial de **Felipe Rocha**, do **FullStack Club**.
