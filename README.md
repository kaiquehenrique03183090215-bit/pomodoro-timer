# 🍅 Pomodoro Timer

Um timer Pomodoro simples, rodando inteiramente no navegador — sem dependências, sem build, apenas um arquivo HTML.

## ✨ Funcionalidades

- **Três modos de sessão**: Foco (25 min), Pausa (5 min) e Pausa Longa (15 min)
- **Anel de progresso animado** mostrando o tempo restante visualmente
- **Troca automática de tema** de acordo com o modo atual (cores diferentes para foco e pausas)
- **Indicadores de sessão** (pontos) para acompanhar quantos pomodoros foram concluídos no ciclo
- **Estatísticas** de sessões concluídas e minutos totais trabalhados
- **Som de notificação** ao final de cada sessão, usando a Web Audio API
- **Notificações em tela** (toasts) com mensagens contextuais

## 🚀 Como usar

1. Baixe ou clone este repositório.
2. Abra o arquivo `index.html` em qualquer navegador moderno.
3. Clique no botão central (▶) para iniciar o timer.
4. Use os botões laterais para reiniciar (↺) ou pular para a próxima sessão (⏭).
5. Alterne entre os modos "Foco", "Pausa" e "Pausa Longa" pelas abas no topo.

Não é necessário instalar nada — é um projeto 100% client-side (HTML, CSS e JavaScript puros).

## 🛠️ Tecnologias

- HTML5
- CSS3 (com `backdrop-filter`, transições e variáveis de tema via classes no `body`)
- JavaScript (vanilla, sem frameworks)
