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

## Segurança

A chave (`apiKey`) no `index.html` é pública por desenho do Firebase. Quem protege os dados são as regras do Firestore: leitura para todos, escrita apenas para o e-mail do administrador.

## Tabelas de confrontos

- **Balanceada** (padrão): cada participante faz dupla com todos uma vez e enfrenta cada adversário exatamente 2 vezes.
- **Original**: parcerias do regulamento, com jogos na sequência 1ª×2ª e 3ª×4ª dupla (alguns pares se enfrentam mais de 2 vezes).

Uma seção de validação, no fim da página de administração, confere as regras da tabela escolhida.
