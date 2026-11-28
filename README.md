# Matemática em Movimento

Trabalho final da disciplina **Jogos Eletrônicos e Gamificação na Educação**, do curso de Licenciatura em Computação da Universidade Federal do Paraná (UFPR), Setor Palotina.

Matemática em Movimento é um jogo educativo desenvolvido em Python com Pygame. Estudantes do 1º ao 5º ano do Ensino Fundamental praticam contagem e operações matemáticas em partidas individuais ou em dupla no mesmo computador.

## Como instalar e executar

1. Instale o Python 3.11 pelo [site oficial do Python](https://www.python.org/downloads/). No Windows, marque **Add Python to PATH** se essa opção aparecer no instalador.
2. Baixe o projeto pelo botão **Code → Download ZIP** do GitHub e extraia o arquivo. Se você já usa Git, também pode clonar o repositório:

   ```sh
   git clone https://github.com/JVGomes6/Game_Mat_em_Mov.git
   cd Game_Mat_em_Mov
   ```

3. Abra um terminal na pasta que contém `main.py` e `requirements.txt`.
4. Execute os comandos do seu sistema. Eles criam um ambiente virtual, instalam o Pygame e abrem o jogo.

   **Windows (PowerShell)**

   ```powershell
   py -3.11 -m venv .venv
   .\.venv\Scripts\python.exe -m pip install -r requirements.txt
   .\.venv\Scripts\python.exe main.py
   ```

   **macOS ou Linux**

   ```sh
   python3.11 -m venv .venv
   ./.venv/bin/python -m pip install -r requirements.txt
   ./.venv/bin/python main.py
   ```

Para jogar novamente, abra o terminal na mesma pasta e repita apenas o último comando. Mantenha as pastas `telas/` e `audio/` ao lado de `main.py`, pois o jogo carrega as imagens e os sons delas.

## Executar e publicar na web

O jogo pode ser convertido para WebAssembly com Pygbag e publicado no GitHub Pages, sem exigir instalação no computador do usuário.

```powershell
py -3.11 -m pip install pygbag
pygbag --build --ume_block=0 .
```

O resultado será criado em `build/web/`. A pasta pode ser enviada para um provedor de hospedagem estática. Este repositório inclui um fluxo do GitHub Actions que publica automaticamente essa pasta no GitHub Pages sempre que houver alterações na branch `main`.

Para usar um domínio próprio:

1. Registre o domínio em um provedor de DNS.
2. No GitHub, abra **Settings → Pages** e configure o domínio personalizado.
3. Para `jogomatematico.com.br`, configure os registros `A` do domínio com `185.199.108.153`, `185.199.109.153`, `185.199.110.153` e `185.199.111.153`.
4. Opcionalmente, adicione os registros `AAAA` oficiais do GitHub Pages para IPv6.
5. O arquivo `CNAME` deste repositório já contém `jogomatematico.com.br` e é incluído automaticamente na publicação.

O DNS pode levar algumas horas para propagar. A publicação não inclui o arquivo `CNAME` automaticamente porque o domínio escolhido ainda não foi informado.

Se o terminal não reconhecer `py -3.11` ou `python3.11`, confira a instalação do Python. No Windows, se `python --version` mostrar Python 3.11, também é possível criar o ambiente com `python -m venv .venv`.

## Estrutura do projeto

Após clonar o repositório ou extrair o ZIP, a pasta do projeto deve ter esta estrutura. Os arquivos de imagem e áudio individuais foram omitidos da árvore.

```text
Game_Mat_em_Mov/
├── audio/                         # Trilha e efeitos sonoros
├── telas/
│   ├── telaStart/                 # Menu inicial
│   ├── telaMod/                   # Seleção de modo
│   ├── telaAno/                   # Seleção de ano escolar
│   ├── telaPause/                 # Menu de pausa
│   ├── telaJogo/
│   │   ├── milho.png              # Figura usada nas questões de contagem
│   │   ├── one/                   # Arte do modo individual
│   │   ├── mult/                  # Arte do modo em dupla
│   │   ├── teclado/
│   │   │   ├── tecle1/            # Teclado do modo individual
│   │   │   └── tecle2/
│   │   │       ├── jogador1/
│   │   │       └── jogador2/
│   │   └── vida/
│   │       ├── vida_1/
│   │       └── vida2/
│   └── TelaGameO/
│       ├── telGO_1/               # Resultados do modo individual
│       └── TelGO_2/               # Resultados do modo em dupla
├── main.py                        # Ponto de entrada, telas e eventos
├── config.py                      # Configurações e caminhos dos recursos
├── game_logic.py                  # Questões, regras e estado da partida
├── audio_jogo.py                   # Trilha e efeitos sonoros
├── informacoes_jogo.py             # Guia de informações dentro do jogo
├── requirements.txt               # Dependência do jogo
├── README.md
├── .gitignore
├── GDD_Mat_em_Mov_e.pdf
├── Ficha_ideias_Concluida_e.pdf
└── Matematica-em-Movimento.pptx.pdf
```

O ambiente virtual `.venv/` é criado no passo de instalação. O Python pode criar a pasta `__pycache__/` ao executar o jogo.

## Como jogar

1. Na tela inicial, clique em **Jogar**, escolha o modo individual ou em dupla e selecione o ano escolar.
2. Digite a resposta usando o teclado físico ou clique nos números da calculadora na tela. No modo em dupla, o jogador 1 usa os números da fileira superior e **Enter**. O jogador 2 usa o teclado numérico e seu **Enter**.
3. Cada jogador tem três vidas e 30 segundos por questão. Uma resposta correta vale um pulo. Uma resposta errada ou o tempo esgotado custa uma vida.
4. Use o botão de pausa ou pressione **Esc**, **P** ou **Espaço** para pausar ou retomar. No menu de pausa, também é possível recomeçar ou voltar ao início.
5. A partida termina quando todos os participantes ficam sem vidas. A tela de resultados mostra os pulos, acertos e erros por operação.

O botão **i** da tela inicial abre o guia de informações.

## Documentação do trabalho

- [Game Design Document (GDD)](GDD_Mat_em_Mov_e.pdf)
- [Ficha de Ideias](Ficha_ideias_Concluida_e.pdf)
- [Slides da apresentação](Matematica-em-Movimento.pptx.pdf)
