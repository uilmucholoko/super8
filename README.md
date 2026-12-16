# Super 8 de Beach Tennis · Confraternização 2026 Perna de Pau

Sistema de campeonato Super 8 (8 jogadores, duplas rotativas, classificação individual) em **um único arquivo** (`index.html`), com dados em tempo real no Firebase (Cloud Firestore).

| Endereço | Para quê |
|---|---|
| `https://uilmucholoko.github.io/super8/` | **Consulta** pública, somente leitura, atualiza sozinha |
| `https://uilmucholoko.github.io/super8/#admin` | **Administração**: pede login (e-mail e senha) e libera a edição |

## Configuração (uma vez só)

1. **Firestore**: Firebase Console → Criação → *Firestore Database* → *Criar banco de dados* → modo de produção.
2. **Regras**: aba *Regras* do Firestore → cole o conteúdo de `firestore.rules` (trocando `SEU_EMAIL_AQUI` pelo e-mail do administrador) → *Publicar*.
3. **Login**: *Authentication* → *Método de login* → ativar *E-mail/senha*; aba *Usuários* → adicionar o e-mail e a senha do administrador.
4. **Domínio autorizado**: *Authentication* → *Configurações* → *Domínios autorizados* → adicionar `uilmucholoko.github.io`.
5. **GitHub Pages**: repositório → *Settings* → *Pages* → *Deploy from a branch* → `main` / `(root)`.

## Link de acesso direto do administrador

Na tela de login (`#admin`), o botão **Entrar e copiar link de acesso direto** gera um link que abre a administração **sem pedir senha**. Quem tiver o link é administrador: envie só a quem vai lançar placares (por exemplo, em mensagem privada).

- O login vai no trecho depois do `#` do endereço, que nunca é enviado a nenhum servidor, e é apagado da barra de endereço assim que a página abre.
- Se o link vazar ou a senha mudar, troque a senha no Firebase (Authentication → Usuários) e gere um link novo.

## Segurança

A chave (`apiKey`) no `index.html` é pública por desenho do Firebase. Quem protege os dados são as regras do Firestore: leitura para todos, escrita apenas para o e-mail do administrador.

## Tabela de confrontos

Cada participante faz dupla com todos os outros exatamente uma vez, joga uma vez por rodada (7 rodadas, 14 jogos) e enfrenta cada adversário exatamente 2 vezes.
