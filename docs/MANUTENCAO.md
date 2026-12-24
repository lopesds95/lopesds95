# Guia de manutenção do perfil

Este repositório é especial: seu nome é igual ao usuário, e o arquivo `README.md` da branch `main` aparece no perfil público do GitHub.

## Arquivos

| Arquivo | Função |
| --- | --- |
| `README.md` | Apresentação pública, competências e portfólio |
| `assets/banner.svg` | Banner principal |
| `assets/pixel-mark.svg` | Monograma LL |
| `docs/MANUTENCAO.md` | Este guia |

## Como editar sem instalar programas

1. Abra o [README.md](https://github.com/lopesds95/lopesds95/blob/main/README.md).
2. Clique no ícone de lápis (**Edit this file** / **Editar arquivo**).
3. Ajuste o conteúdo na aba de edição. Use a prévia (**Preview**) para verificar o resultado.
4. Clique em **Commit changes** / **Confirmar alterações**.
5. Escreva uma mensagem curta, por exemplo: `docs: atualiza tecnologias do perfil`.
6. Para ajustes simples neste repositório pessoal, confirme o commit diretamente na branch `main`. Para aprender revisão de código ou mudanças maiores, crie uma branch e abra um pull request.
7. Confira o resultado no [perfil público](https://github.com/lopesds95).

## Markdown básico

- `## Título` cria uma seção.
- `**texto**` cria negrito.
- `- item` cria uma lista.
- `[Nome](https://exemplo.com)` cria um link.
- `![Descrição](assets/banner.svg)` insere uma imagem.

## Identidade visual

| Cor | Código |
| --- | --- |
| Verde escuro | `#12382D` |
| Creme | `#F4EBD5` |
| Amarelo | `#E9C54B` |
| Verde suave (apoio) | `#75AB8C` |

Os elementos visuais são SVGs estáticos, sem scripts nem dependências externas. Eles podem ser substituídos por imagens novas na pasta `assets/`. Mantenha o caminho no README correspondente ao nome do arquivo e preserve os textos alternativos.

## Quando publicar novos projetos

- Crie um repositório separado para cada projeto.
- Inclua descrição, objetivo, tecnologias, instruções de uso e exemplos.
- Adicione o link real do repositório à seção de portfólio apenas depois de publicado.
- Nunca envie credenciais, tokens, chaves privadas, planilhas reais de clientes ou dados corporativos confidenciais. Para projetos corporativos, confirme propriedade e permissão de publicação com a empresa.
- Confira se o projeto pode ser público ou deve ser privado antes de publicar.

## Histórico e recuperação

No repositório, abra o histórico de commits para consultar versões anteriores. Antes de restaurar uma versão, analise as alterações que serão revertidas. Evite sobrescrever o histórico da branch principal.

## Registro de configuração inicial

- Substituição do README padrão pela apresentação profissional em português.
- Inclusão de banner e monograma estáticos em pixel art, com identidade visual própria.
- Inclusão deste guia.
- Manutenção do commit original como ancestral da atualização.
- Portfólio indicado como em preparação, sem links fictícios ou dados corporativos.
