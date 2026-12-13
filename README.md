# Skill Designer para Muse AI

Uma skill de design frontend para a sua Muse AI criar páginas web mais limpas, sem aquela cara exagerada de página feita por IA.

A ideia central é simples: base limpa primeiro, efeitos pequenos depois, um de cada vez. A skill segura o exagero visual que páginas geradas por IA costumam ter, como banner de abertura de marketing em página utilitária, selos e chips decorativos, fileira de números de enfeite, cards com borda dentro de cards e texto cheio de travessões. No lugar disso, ela pede página que abre direto no conteúdo quando o formato pede, no máximo 2 famílias de fonte, no máximo 3 tamanhos de texto no corpo da página, agrupamento por espaço e divisórias finas, texto direto e conferência da página pronta no computador e no celular antes de entregar.

## Para quem é

Para quem usa a Muse AI e pede para ela criar ou refazer site, aplicativo web ou Space em que o design visual importa. A skill fica salva na Muse e entra em ação nesses pedidos, sem você precisar repetir as regras toda vez.

## Como instalar na sua Muse

### Jeito fácil: pedir para ela instalar

Copie o texto abaixo, cole na conversa com a sua Muse e envie:

```text
Quero que você instale uma skill customizada chamada gemini_frontend_design, a partir do repositório https://github.com/FlypbDevelop/muse-designer-skill

Faça exatamente isto:

1. Leia os arquivos gemini_frontend_design/SKILL.md e gemini_frontend_design/skill.yaml desse repositório.
2. Salve os dois, com o conteúdo idêntico ao do repositório, sem resumir, sem traduzir e sem mudar as regras, na pasta ~/workspace/custom-skills/gemini_frontend_design/ do seu workspace.
3. Se você não tiver as skills tv_app_installation_guides e ftvs_play_tv_review, pode apagar só a linha do escopo da SKILL.md que menciona essas duas skills. Não altere mais nada.
4. Depois de salvar, confirme para mim: onde salvou, se a skill aparece na sua busca de skills e um resumo curto de quando você vai usá-la.
5. Não aplique a skill em nenhuma página ainda. Só salve e confirme. Eu peço o teste depois.
```

### Jeito manual

1. Baixe a pasta `gemini_frontend_design` deste repositório, com os arquivos `SKILL.md` e `skill.yaml` dentro.
2. Coloque a pasta em `~/workspace/custom-skills/` no workspace da sua Muse, ficando `~/workspace/custom-skills/gemini_frontend_design/`.
3. Peça para a sua Muse confirmar que a skill aparece na busca de skills dela.

## Como testar depois de instalar

O arquivo [TESTE-VALIDACAO.md](TESTE-VALIDACAO.md) traz 2 prompts prontos para copiar e colar:

1. O primeiro confere se a Muse salvou a skill no caminho certo e entendeu quando usar e quando não usar.
2. O segundo é o teste prático: a mesma página simples feita sem a skill e depois com a skill, para você comparar lado a lado e decidir olhando as duas. Quem valida é você, não ela.

O que esperar da versão com a skill: página mais limpa que a versão sem, abrindo direto no conteúdo, sem enfeite decorativo, com texto direto e sem rolagem horizontal nem texto cortado no celular. Efeito pequeno só depois da base limpa, um de cada vez.

## Uma nota sobre o escopo

A skill traz uma linha de escopo que deixa guias de instalação em TV e telas de TV do Ftvs Play para outras skills, porque esses seguem um padrão simples e objetivo próprio. Se a sua Muse não tem essas outras skills, você pode apagar só essa linha da `SKILL.md` ao instalar. O resto fica igual.

## Crédito e licença

O método vem da skill `gemini-frontend-design` do Google Gemini, publicada em https://github.com/google-gemini/demolab/tree/main/skills/gemini-frontend-design, adaptada aqui para as ferramentas da Muse AI. Mantenha esse crédito ao compartilhar.

Licença Apache-2.0. Veja o arquivo [LICENSE](LICENSE).
