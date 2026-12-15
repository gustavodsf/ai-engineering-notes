Assisti um vídeo de um Staff Engineer com 50 dicas de Claude Code. Metade eu já fazia. A outra metade me fez repensar umas coisas.

O que mais bateu com a minha rotina:

1. Contexto é tudo. Sessão inchada piora o agente.
Antes de fechar: "salva o progresso em PROGRESS.md"
Na próxima: /clear e "lê @PROGRESS.md e continua"
Evito /resume em sessão longa, porque ele traz todo o lixo junto.

2. Plano antes de código.
Shift+Tab até o modo de plano. Decisão de negócio fechada antes da primeira linha.

3. CLAUDE.md curto, com regras críticas no topo.
/init para começar, e depois peço ao próprio Claude para atualizar as regras quando algo dá errado.

4. Dar ao agente como se verificar.
Comandos de teste, lint e build escritos no CLAUDE.md. Sem isso ele "acha" que terminou.

5. Olhar o tanque.
/context mostra quanto do contexto já foi. /mcp mostra quais conexões estão ativas.

6. Worktree por agente.
git worktree add ../feature-x -b feature-x
Rodo Claude, Codex e Grok em paralelo, cada um no seu espaço.

E uma coisa que aprendi do jeito difícil: limite o que o agente pode fazer sozinho. Hoje, nos meus fluxos, agente nenhum dá push, responde comentário ou abre PR em repo de empresa sem o meu ok. Ele monitora, avisa e espera.

Próximo teste: hooks que bloqueiam comando destrutivo e rodam o formatter depois de cada edição.

Agente bom não é o que faz tudo sozinho. É o que faz bem o que você deixou ele fazer.

Link do vídeo nos comentários.

#ClaudeCode #AIcoding #EngenhariaDeSoftware

---

## Primeiro comentário

Vídeo: https://www.youtube.com/watch?v=mZzhfPle9QU

Artigo no dev.to: [DEV.TO LINK] (preencher na hora de publicar, depois que o artigo estiver no ar)
