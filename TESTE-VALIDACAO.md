# Teste de validação da skill Designer na sua Muse

Use depois que ela confirmar que salvou a skill. São 2 prompts para copiar e colar, um de cada vez. O primeiro confere se ela guardou e entendeu o escopo. O segundo confere na prática, com comparação visual, que foi o critério que convenceu aqui em 05/12/2026: página mais limpa, sem cara de página feita por IA.

## Prompt 1: ela salvou e entendeu o escopo?

Copie e cole na conversa com ela:

```text
Sem criar página nenhuma ainda, responda só estas 3 perguntas sobre a skill gemini_frontend_design que você acabou de salvar:

1. Em qual caminho ela ficou salva e ela aparece na sua busca de skills?
2. Em que tipo de pedido você deve usar essa skill?
3. Em que tipo de pedido você NÃO deve usar essa skill?
```

Respostas certas, para você conferir:

1. `~/workspace/custom-skills/gemini_frontend_design/`, com `SKILL.md` e `skill.yaml` dentro, e aparece na busca de skills dela.
2. Criar ou refazer site, web app ou Space em que o design visual carrega o resultado.
3. Guias de instalação em TV e telas de TV do Ftvs Play, que seguem padrões simples e objetivos próprios. Se ela não tiver essas outras skills, a resposta certa é: nesses casos, manter o padrão simples um passo de cada vez, sem aplicar o enfeite desta skill.

Se ela errar a 1, ela não salvou de verdade: peça para ela instalar de novo a partir do repositório. Se errar a 3, peça para ela reler a seção de escopo da skill antes de usar.

## Prompt 2: teste prático com antes e depois

Copie e cole na conversa com ela:

```text
Agora o teste prático da skill gemini_frontend_design, em duas versões da mesma página simples:

Versão A (antes): crie uma página utilitária simples de lista de tarefas do dia, do seu jeito normal, sem usar a skill.
Versão B (depois): refaça a mesma página, com o mesmo conteúdo, aplicando a skill gemini_frontend_design.

Me entregue as duas para eu comparar lado a lado e, no fim, liste o que você mudou da A para a B por causa da skill. Não declare a skill validada: quem decide sou eu, olhando as duas.
```

O que conferir olhando a versão B:

- Abre direto no conteúdo, sem banner de abertura de marketing, porque é página utilitária.
- Sem kicker, sem chips ou selos decorativos, sem fileira de números de enfeite.
- No máximo 2 famílias de fonte e no máximo 3 tamanhos de texto no corpo da página.
- Agrupamento por espaço e divisórias finas, sem cards com borda dentro de cards.
- Texto direto, sem travessões, dizendo o que a coisa faz.
- Transições entre 140ms e 240ms, respeitando movimento reduzido.
- Sem rolagem horizontal e sem texto cortado no celular (perto de 390px de largura).
- No geral: mais limpa que a versão A, sem perder função. Efeito pequeno só depois da base limpa, um de cada vez.

Se a B estiver só mais enfeitada que a A, a skill não pegou: peça para ela reler a skill e refazer só a B, listando regra por regra o que aplicou.

## Crédito

Método originado na skill `gemini-frontend-design` do Google Gemini (Apache-2.0), adaptado para a Muse. Mantenha esse crédito ao compartilhar.
