Por que o Chrome e o VS Code aceitam milhares de extensões sem ninguém mexer no código principal?

Assisti um vídeo do Bernardo Lobato sobre arquitetura microkernel, também chamada de arquitetura de plugins. A ideia é ter um núcleo mínimo com o fluxo principal e plugins independentes que estendem esse núcleo.

Ela se sustenta em três pontos:

- Contrato: o que o núcleo expõe para o plugin. Só o necessário, sem detalhe interno.
- Registro: o catálogo que diz quais plugins existem, a versão e qual contrato cada um implementa.
- Independência: um plugin não conversa com outro. Tudo passa pelo núcleo.

O exemplo dele é pagamento. Pix, cartão e boleto são plugins. O núcleo consulta o registro e chama o plugin certo, sem nenhum if de "se for Pix". Meio de pagamento novo é só mais um plugin registrado.

Percebi que montei meu fluxo de SDLC com agentes quase assim, sem chamar pelo nome. Tem um núcleo com as regras e o processo, e as lanes de CI e de issues entram como peças separadas. Instalo só as que cada projeto precisa:
install.sh --track <repo> --lanes ci,issue

E o cuidado que ele aponta vale aqui também. Mudar o contrato afeta todos os plugins de uma vez. Toda vez que mexo no núcleo das regras, preciso revisar todas as lanes.

Quando faz sentido: fluxo principal estável e muita variação em pontos bem definidos, como regra por cliente, integração com parceiro ou meio de pagamento.

Quando evitar: pouca variação, ou partes que precisam conversar o tempo todo. Aí o plugin vira complexidade sem retorno.

Link do vídeo nos comentários.

#ArquiteturaDeSoftware #SystemDesign #EngenhariaDeSoftware

---

## Primeiro comentário

Vídeo: https://www.youtube.com/watch?v=Q6BveEcp7G0

Artigo no dev.to: [DEV.TO LINK] (preencher na hora de publicar, depois que o artigo estiver no ar)
