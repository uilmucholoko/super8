# Super 8 de Beach Tennis · Confraternização 2026 Perna de Pau

Sistema de campeonato Super 8 (8 jogadores, duplas rotativas, classificação individual) em **um único arquivo** (`index.html`), com dados em tempo real no Firebase (Cloud Firestore).

| Endereço | Para quê |
|---|---|
| `https://uilmucholoko.github.io/super8/` | **Consulta** pública, somente leitura, atualiza sozinha |
| `https://uilmucholoko.github.io/super8/#admin=CÓDIGO` | **Administração**: só abre com o código secreto no final do link |
| `https://uilmucholoko.github.io/super8/por-do-sol/` | **Segunda versão** (tons de pôr do sol), consulta pública. Dados separados: documento `campeonato2/estado` |
| `https://uilmucholoko.github.io/super8/por-do-sol/#admin=CÓDIGO` | Administração da segunda versão, com **código próprio** (diferente da primeira) |
| `https://uilmucholoko.github.io/super8/areia-movedica/` | **Terceira versão** (Areia Movediça, tons de vinho), consulta pública. Dados separados: `campeonato3/estado` |
| `https://uilmucholoko.github.io/super8/areia-movedica/#admin=CÓDIGO` | Administração da terceira versão, com **código próprio** |

## Configuração (uma vez só)

1. **Firestore**: Firebase Console → Criação → *Firestore Database* → *Criar banco de dados*.
2. **Regras**: aba *Regras* do Firestore → cole o conteúdo de `firestore.rules` (cobre as duas versões) → *Publicar*.
3. **GitHub Pages**: repositório → *Settings* → *Pages* → *Deploy from a branch* → `main` / `(root)`.

## Código do administrador

O código **não está neste repositório**: o `index.html` guarda apenas o hash SHA-256 dele (`ADMIN_HASH`). Para trocar o código, gere o hash do novo código e substitua `ADMIN_HASH`:

```
printf '%s' 'NOVO_CODIGO' | sha256sum
```

Use um código longo e aleatório (letras e números). Link com código errado ou sem código abre só a consulta.

## Segurança (limites)

O código apenas **esconde a tela de administração**. As regras do Firestore deixam gravar no documento `campeonato/estado` sem login, então quem souber chamar o Firestore diretamente (a configuração do projeto é pública) conseguiria alterar os resultados. Isso é aceitável para um evento entre conhecidos. Se precisar de proteção real, volte a usar Firebase Authentication com regras por e-mail.

## Tabela de confrontos

Cada participante faz dupla com todos os outros exatamente uma vez, joga uma vez por rodada (7 rodadas, 14 jogos) e enfrenta cada adversário exatamente 2 vezes.
