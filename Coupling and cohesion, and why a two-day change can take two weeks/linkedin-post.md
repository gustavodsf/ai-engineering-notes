"É coisa de dois dias." Virou duas semanas.

Quem nunca? Assisti um vídeo do Elemar Jr sobre acoplamento e coesão que explica exatamente por quê. O exemplo é um cupom de desconto numa plataforma de cursos. A regra é simples, mas mexeu em cinco lugares, e só dois tinham a ver com o cupom.

O que mudou minha forma de olhar é que acoplamento não é um só. O Elemar propõe cinco tipos.

1. Estrutural: um código chama o outro. O compilador te avisa.
2. Dados: dois lugares leem a mesma tabela. Ninguém te avisa.
3. Comportamental: você depende de uma suposição, tipo "preço do curso = valor pago". Costuma ser descoberto em produção.
4. Temporal: um serviço precisa do outro no ar, ao mesmo tempo.
5. Implantação: mudou um texto, sobe tudo junto.

Colocar uma fila no meio derruba o temporal, mas o de dados continua do mesmo tamanho. Então a pergunta que ajuda é "está acoplado em quê?".

Já vivi isso em PR. A regra parecia simples, o review achou config em cache, valor padrão escondendo chave faltando, decisão sendo recalculada num passo depois. Nada disso aparecia no diagrama.

A dica prática que mais gostei é que o histórico do git mostra o acoplamento real, aquele que o diagrama não mostra. Arquivos que mudam juntos com frequência estão acoplados, com ou sem seta no diagrama.
git log --since="6 months ago" --name-only --format="@%h" | awk '/^@/{n=0;next} NF{f[n++]=$0; for(i=0;i<n-1;i++) p[f[i]" | "f[n-1]]++} END{for(k in p) print p[k], k}' | sort -rn | head -20

E o contraponto é que desacoplar cedo demais também custa. Só vale pagar quando o acoplamento é forte, as partes estão longe e mudam muito.

Link do vídeo nos comentários.

#ArquiteturaDeSoftware #EngenhariaDeSoftware

---

## Primeiro comentário

Vídeo: https://www.youtube.com/watch?v=H5uaRt1n8ew

Artigo no dev.to: [DEV.TO LINK] (preencher na hora de publicar, depois que o artigo estiver no ar)
