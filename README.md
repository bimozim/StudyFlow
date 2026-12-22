# StudyFlow

Aplicação web para organizar estudos, acompanhar cursos e visualizar a evolução da aprendizagem. Desenvolvida com HTML, CSS e JavaScript puro, com interface responsiva e suporte a instalação como PWA.

## Funcionalidades

- Cadastro de cursos, instituições e cargas horárias.
- Registro de horas e minutos estudados, com anotações.
- Quadro Kanban: planejado, em andamento e concluído.
- Progresso individual de cada curso.
- Agenda de estudos e gráficos mensais.
- Metas semanais personalizáveis, com indicadores de cumprimento.
- Exportação e importação de backups em JSON.
- Interface escura adaptada a celulares e computadores.

## Executar localmente

Clone o repositório e inicie um servidor HTTP:

```bash
git clone https://github.com/bimozim/StudyFlow.git
cd StudyFlow
python -m http.server 8000
```

Acesse http://localhost:8000 no navegador. Não há dependências de terceiros nem etapa de build.

## Instalar no iPhone

Acesse o aplicativo hospedado em HTTPS usando o Safari, toque em **Compartilhar** e escolha **Adicionar à Tela de Início**. O manifesto permite abrir o app em modo independente do navegador.

## Privacidade

A primeira execução começa sem cursos ou histórico cadastrados. Os registros são armazenados no `localStorage` do navegador; o aplicativo não possui servidor de banco de dados, autenticação ou sincronização entre dispositivos. Ao limpar os dados do navegador, os registros podem ser perdidos. Exporte backups regularmente e mantenha-os em um local privado. Não envie arquivos de backup, senhas ou dados pessoais para este repositório.

## Hospedagem

O aplicativo pode ser publicado como site estático. Configure a raiz do repositório como diretório de publicação, sem comando de build. Utilize HTTPS para habilitar o service worker e os recursos de PWA.

## Tecnologias

HTML5 · CSS3 · JavaScript · Web Storage · Web App Manifest · Service Worker
