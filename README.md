# Estuda Comigo — versão 0.2

Aplicativo de estudos gamificado, responsivo e de código aberto (licença MIT), pensado para funcionar no celular como PWA.

## O que já funciona
- Interface adaptada para celular.
- Catálogo de 15 matérias; ao tocar em uma matéria, a pessoa vê as aulas disponíveis daquela trilha.
- Aulas com explicações, exemplos e questões de múltipla escolha com feedback.
- XP, aulas concluídas, sequência de dias e conquistas.
- Progresso salvo localmente no navegador do aparelho.
- Manifesto e service worker para instalação/cache como PWA.

## Conteúdo desta versão
Há aulas demonstrativas iniciais de Português, Matemática, História, Geografia, Biologia, Química, Filosofia, Inglês e Espanhol. As demais trilhas aparecem no catálogo e serão preenchidas em etapas. O conteúdo não representa ainda o curso anual completo.

## Como testar
Abra `index.html` em um navegador moderno para testar a versão básica. Para testar a instalação PWA, publique a pasta em um endereço HTTPS (por exemplo, GitHub Pages) e abra o endereço no Chrome do Android. No menu do navegador, escolha **Instalar app** ou **Adicionar à tela inicial**.

## Privacidade e progresso
O progresso é guardado no armazenamento local do navegador (`localStorage`). Nesta versão, ele não é sincronizado entre aparelhos nem enviado para uma conta.

## Código aberto
Licença MIT. Você pode usar, estudar, modificar e compartilhar este projeto, mantendo o aviso de licença.
