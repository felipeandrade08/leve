# Leve — instruções do projeto

App PWA de alimentação e hábitos (emagrecer, manter, ganhar peso, ganhar massa), criado por **Felipe Andrade**.
Publicado na Vercel a partir da branch `main`: https://leve-umber.vercel.app/

## Regras fixas do dono do projeto

1. **Toda atualização deve incluir mensagens motivacionais novas.** Acrescente pelo menos 5 frases inéditas no objeto `MOTIV` em `index.html` (em `all` para saúde e hábitos, em `vida` para motivação sobre a vida em geral, e quando fizer sentido nos objetivos `perder`, `manter`, `ganhar`, `massa`). As frases devem ser originais (nada copiado de livros, músicas ou autores), curtas, em português do Brasil, positivas e sem culpa ou pressão sobre o corpo.
2. Manter o crédito **"Criado com carinho por Felipe Andrade"** e o botão de WhatsApp (`OWNER` em `index.html`).
3. Os dados das pessoas ficam só no aparelho (localStorage/IndexedDB). Não adicionar coleta de nomes ou dados de saúde em servidor sem o dono pedir.

## Ao publicar

- Aumente a versão do cache em `sw.js` (`const CACHE = 'leve-vN'`) para os celulares receberem a atualização.
- Teste no tamanho de celular antes de enviar.
- Commits com mensagem em português explicando o que mudou.
