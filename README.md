## 💻 JSDebug
![JS Debug](public/jsdebug.png)
🔗 [Acesse o projeto](https://jsdebug.vercel.app/)

<br>

## 📌 Sobre o Projeto
Acompanhe o fluxo do seu código usando mensagens estilizadas no console.log().

No editor, você personaliza a mensagem e o estilo, vê o resultado em tempo real e copia o código gerado com um clique. Os estilos ajudam a distinguir mensagens que indicam o início de uma operação, uma resposta da API, um evento ou um erro.

<br>

## ✔️ Funcionalidades
- Personalização da mensagem, cores, tamanho e peso da fonte, espaçamento e borda.
- Prévia em tempo real do log estilizado.
- Geração e cópia do código console.log() com um clique.
- Geração de logs com IA a partir de uma descrição.
- Persistência dos logs personalizados no navegador.

<br>

## ⚙️ Tecnologias Utilizadas
- React
- Javascript
- HTML
- CSS
- Vite
- React Router
- LocalStorage
- API do Groq para geração de logs com IA

<br>

## 🧪 Exemplo de Uso
1. Abra o editor e escreva a mensagem que deseja exibir no console.
2. Personalize as cores, a fonte, o espaçamento e a borda, ou descreva o log desejado para receber uma sugestão com IA.
3. Confira o resultado na prévia.
4. Copie o `console.log()` gerado e cole-o no ponto correspondente do seu código.
5. Se quiser reutilizar a configuração, salve o log para acessá-lo novamente no mesmo navegador.

<br>

## 📦 Executar localmente
### Clone o repositório
git clone https://github.com/lucasmrdeveloper/jsdebug

### Acesse a pasta
cd jsdebug

### Instale as dependências
npm install

### Rode o projeto
npm run dev

A geração dos logs com IA usa a rota /api/presets/generate, que precisa da variável de ambiente da API da groq configurada no ambiente de execução.
