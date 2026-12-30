**Português** · [English](README.en.md)

# Formulário com validação em JavaScript

Página de cadastro que confere os campos no navegador e mostra, ao lado de cada um, se está certo ou o que precisa ser corrigido.

Projeto de estudo, desenvolvido acompanhando um vídeo de **Felipe Rocha**, do **Full Stack Club**.

## Regras de validação

A verificação acontece ao clicar em **Enviar**:

| Campo | Regra |
| --- | --- |
| Nome de usuário | Não pode ficar vazio |
| Email | Precisa ter um formato válido |
| Senha | Precisa ter pelo menos 7 caracteres |
| Confirmação de senha | Precisa ser igual à senha |

Quando todos os campos passam, o projeto registra uma mensagem no console do navegador. Ele **não** cria contas nem envia dados para um servidor.

## Tecnologias

HTML5 · CSS3 · JavaScript · Font Awesome · Google Fonts

## Como executar

Não há nada para instalar. Clone o repositório e abra o `index.html` no navegador:

```bash
git clone https://github.com/eubastosdev/estudos_formulario.git
```

Os ícones e a fonte precisam de internet para carregar.

## Estrutura

```text
index.html    Campos do formulário
styles.css    Aparência e estados de erro e sucesso
scripts.js    Regras de validação e mensagens
```

## O que pratiquei

- Interceptar o envio com `preventDefault()`
- Ler e comparar valores dos campos
- Validar email com expressão regular
- Mostrar erro e sucesso trocando classes CSS

## Próximos passos

- [ ] Validar cada campo enquanto a pessoa digita
- [ ] Recusar nomes formados só por espaços
- [ ] Anunciar os erros a leitores de tela com `aria-invalid` e `aria-describedby`

## Créditos

Desenvolvido a partir de um vídeo de **Felipe Rocha**, do **Full Stack Club**.

## Autor

**Luiz** · [GitHub](https://github.com/eubastosdev) · [LinkedIn](https://www.linkedin.com/in/luiz-pereira-3803a4335)
