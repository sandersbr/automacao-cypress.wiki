# Teste “dummy” (ou teste de exemplo)

“**Dummy**” em inglês significa algo como **falso, de teste ou de brincadeira**.

No contexto de programação/testes:

* Um **teste dummy** é um **teste simples que não faz nada real**, apenas serve para **verificar se o sistema de teste está funcionando**.
* Ele **não testa funcionalidades reais do seu site ou app**, apenas confirma que a ferramenta de testes (como o Cypress) está instalada e funcionando corretamente.

-------------------------------
No seu caso:

```javascript
describe('Teste Inicial', () => {
  it('verifica se o Cypress está funcionando', () => {
    expect(true).to.equal(true);
  });
});
```
`expect(true).to.equal(true)` → é um teste dummy porque sempre vai passar, não interage com nada real.
Serve só para você garantir que o Cypress abriu, executou o teste e não deu erro.


-------------------------------
⚡ **Por que fazer teste dummy primeiro?**

1. Confirma que a instalação do Cypress deu certo
2. Evita confusão antes de criar testes reais em sites ou aplicações
3. Dá confiança de que você consegue criar testes de verdade depois