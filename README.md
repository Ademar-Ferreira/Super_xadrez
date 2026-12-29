# ♟️ Treinador de Xadrez (Android)

Aplicativo Android para estudo de aberturas, teste de variantes e treinamento contra repertórios reais extraídos de arquivos **PGN** — projetado para escalar para **mais de 500 mil partidas** com abertura instantânea e consumo mínimo de memória RAM.

Construído em **Kotlin + Jetpack Compose** na interface e **C++17 nativo (NDK / JNI)** no motor tático e no indexador de partidas com leitura direta em disco via **`mmap`**.

![Android](https://img.shields.io/badge/Android-8.0%2B-3DDC84?logo=android&logoColor=white)
![Kotlin](https://img.shields.io/badge/Kotlin-2.0-7F52FF?logo=kotlin&logoColor=white)
![Jetpack Compose](https://img.shields.io/badge/Jetpack%20Compose-Material%203-4285F4?logo=jetpackcompose&logoColor=white)
![C++17](https://img.shields.io/badge/C%2B%2B-17%20NDK%2FJNI-00599C?logo=cplusplus&logoColor=white)

---

## ✨ Funcionalidades

### 1. Dois Modos de Treinamento
* **Modo Sandbox (Livre):** você controla Brancas e Pretas para testar ideias do tipo *"e se eu jogasse isso?"*. A cada lance, o app avalia a precisão da jogada e indica imediatamente a melhor resposta para o outro lado (tanto pelos arquivos PGN quanto pelo motor tático).
* **Modo Treinamento Competitivo:** escolha jogar de Brancas ou Pretas contra **qualquer jogador presente nos seus PGNs** (seus adversários do Chess.com/Lichess ou Grandes Mestres como Kasparov e Fischer), definindo o estilo de resposta (*Mais jogado*, *Melhor aproveitamento* ou *Variado*). Quando a partida sai do repertório salvo, o motor C++ assume automaticamente.

### 2. Alerta de Erros e Setas Visuais
* **Pausa em erros graves (Blunder):** no modo competitivo, detecta quedas táticas ($\ge 2.0$ peões) e hábitos ruins recorrentes nos seus PGNs, permitindo desfazer e tentar outra jogada ou manter o lance.
* **Setas coloridas no tabuleiro:**
  * 🟢 **Verde:** melhor lance tático segundo o motor C++
  * 🔵 **Azul:** lance mais frequente nos arquivos PGN
  * 🩵 **Ciano:** motor e PGN concordam na mesma jogada
  * 🔴 **Vermelho:** erro cometido (blunder ou lance com histórico ruim)
* **Modo Teste Cego:** oculta a tabela PGN e as dicas antes do lance para treinar memória real.

### 3. Tabuleiro Fluido e Regras Oficiais
* **Arrastar e soltar (*Drag & Drop*)** com elevação acima do dedo para não tampar a casa de destino, além do modo clássico de **toque na origem e toque no destino**.
* **Animações suaves** em todos os lances, incluindo roque (`O-O` / `O-O-O`), desfazer e avançar.
* **Detecção automática de fim de jogo:** Xeque-mate, Afogamento, **Empate por Tripla Repetição** (com aviso prévio na 2ª repetição), Regra dos 50 lances e Material Insuficiente.
* **Barra de avaliação** em tempo real, busca rápida de jogadores, cópia da linha em PGN e salvamento automático da sessão.

### 4. Desempenho para 500 mil+ Partidas (~25–45 MB de RAM)
* **Índice binário ordenado + POSIX `mmap`:** em vez de carregar centenas de milhares de partidas na RAM, o C++ mapeia os arquivos binários diretamente do armazenamento e consulta posições por *Zobrist Hash 64-bit* com busca binária em microssegundos.
* **Indexação incremental com checkpoint por byte:** novos `.pgn` são somados ao índice sem reprocessar os antigos; se o app for fechado durante uma indexação grande, retoma exatamente de onde parou.
* **Compatibilidade direta PC ↔ Android:** o formato binário (`GlobalEntry` de 32 bytes / `PlayerEntry` de 36 bytes) é idêntico ao da versão Desktop em C++, permitindo indexar bases gigantes no PC e copiar apenas o cache pronto para o celular.

---

## 📲 Instalação (APK)

1. Baixe o arquivo **`.apk`** na aba [**Releases**](../../releases) deste repositório (ou diretamente na pasta do projeto).
2. No celular Android (versão **8.0 ou superior**), toque no arquivo `.apk` baixado.
3. Caso o Android solicite, autorize a opção **"Instalar apps desconhecidos"** para o seu navegador ou gerenciador de arquivos.
4. Conclua a instalação e abra o **Treinador de Xadrez**.

---

## 📂 Como Adicionar Suas Partidas

Você não precisa descompactar nem mover arquivos manualmente para pastas de sistema — tudo é feito pelo botão **Importar** no canto superior direito do app:

### Opção A — Importar arquivos `.pgn` diretamente no celular
1. Exporte suas partidas em formato `.pgn` (Chess.com, Lichess ou bases públicas).
2. Abra o app, toque em **Importar** e selecione um ou mais arquivos `.pgn`.
3. O indexador C++ processa as partidas em segundo plano enquanto o tabuleiro continua liberado para uso.

### Opção B — Bases grandes (500 mil+ partidas) pré-indexadas no PC *(Instantâneo)*
1. Indexe seus arquivos `.pgn` usando a versão de PC.
2. Copie estes 4 arquivos gerados para a pasta **Downloads** do celular:
   * `xadrez_global.idx`
   * `xadrez_players.idx`
   * `xadrez_players.dat`
   * `xadrez_files.dat`
3. Abra o app, toque em **Importar** e selecione os 4 arquivos de uma vez. A base inteira fica disponível instantaneamente via `mmap`.

> **Quer testar na hora?** Vá na aba **Oponente & Opções** (ou na tela inicial da tabela PGN) e toque em **Exemplos** para carregar partidas clássicas de Kasparov e Fischer.

---

## 🏗️ Arquitetura do Projeto

```text
TreinadorXadrezAndroid/
└── app/src/main/
    ├── cpp/
    │   ├── chess_core.hpp       # Regras do xadrez, Zobrist Hash 64-bit e motor tático C++
    │   ├── pgn_index.hpp        # Parser PGN em streaming, merge externo k-way e leitor POSIX mmap
    │   ├── native_bridge.cpp    # Camada JNI ligando Kotlin ao núcleo C++17
    │   └── CMakeLists.txt       # Compilação nativa (-O3) para arm64-v8a, armeabi-v7a e x86_64
    └── java/com/treinador/xadrez/
        ├── MainActivity.kt      # Tela principal, abas, importador SAF e controles
        ├── ChessViewModel.kt    # Estado reativo (StateFlow), modos e persistência de sessão
        ├── NativeBridge.kt      # Declarações external JNI e modelos de dados
        └── ui/
            ├── ChessBoardView.kt # Tabuleiro em Canvas (drag-and-drop, animações, setas, eval bar)
            └── Theme.kt          # Tema escuro Material 3
