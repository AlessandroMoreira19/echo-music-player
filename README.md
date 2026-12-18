<div align="center">
  <p>
    <img src="./assets/mascote_fones.png" width="68" alt="Mascote Nyx com fones" />
    <img src="./assets/mascote_som.png" width="68" alt="Mascote Nyx ouvindo som" />
    <img src="./assets/mascote_voando.png" width="68" alt="Mascote Nyx voando" />
    <img src="./assets/mascote_play.png" width="68" alt="Mascote Nyx play" />
  </p>

  <h1>Echo Music Player</h1>

  <p>
    Aplicativo multiplataforma (Android &amp; Web) de reprodução musical com arquitetura híbrida <strong>Offline-First</strong>, parser binário ID3v2 em JavaScript puro e sincronização em tempo real no Firebase.
  </p>

  <p>
    <a href="https://echo-music-player-xi.vercel.app" target="_blank">
      <img src="https://img.shields.io/badge/Demo_ao_Vivo-000000?style=for-the-badge&logo=vercel&logoColor=white" alt="Acessar Demo ao Vivo" />
    </a>
  </p>

  <p>
    <img src="https://img.shields.io/badge/React_Native-0.88-61DAFB?style=flat-square&logo=react&logoColor=black" alt="React Native" />
    <img src="https://img.shields.io/badge/Expo-58-000020?style=flat-square&logo=expo&logoColor=white" alt="Expo" />
    <img src="https://img.shields.io/badge/JavaScript-ES6+-F7DF1E?style=flat-square&logo=javascript&logoColor=black" alt="JavaScript" />
    <img src="https://img.shields.io/badge/Firebase-Auth_%26_RTDB-FFCA28?style=flat-square&logo=firebase&logoColor=black" alt="Firebase" />
    <img src="https://img.shields.io/badge/Offline--First-AsyncStorage-10B981?style=flat-square" alt="Offline-First" />
  </p>
</div>

---

## Sobre o Projeto

Reprodutores locais convencionais não mantêm histórico de audição nem playlists sincronizadas entre sessões, enquanto plataformas de streaming dependem de conectividade contínua. O **Echo Music Player** resolve essa lacuna combinando armazenamento local de arquivos `.mp3` no dispositivo com sincronização na nuvem.

A aplicação lê metadados **ID3v2** e capas embutidas diretamente a partir dos bytes dos arquivos de áudio, executa reprodução em primeiro e segundo plano via `expo-audio`, oferece manipulação de fila por gestos nativos e sincroniza playlists e estatísticas por usuário autenticado no **Firebase Realtime Database**.

▶️ **Demonstração em vídeo:** [Assistir no YouTube](https://www.youtube.com/watch?v=-DrfFa8kz2U)

| Reproduzir | Playlists | Buscar | Biblioteca | Estatísticas |
| :---: | :---: | :---: | :---: | :---: |
| <img src="./docs/prints/print_reproduzir.jpg" width="155" alt="Tela Reproduzir" /> | <img src="./docs/prints/print_playlists.jpg" width="155" alt="Tela Playlists" /> | <img src="./docs/prints/print_buscar.jpg" width="155" alt="Tela Buscar" /> | <img src="./docs/prints/print_listar.jpg" width="155" alt="Tela Biblioteca" /> | <img src="./docs/prints/print_estatisticas.jpg" width="155" alt="Tela Estatísticas" /> |

---

## Funcionalidades Principais

- **Player com áudio em 1º e 2º plano:** controles completos de reprodução, barra de progresso com *scrubbing* dedicado, metadados/capa na tela de bloqueio Android (`shouldPlayInBackground`) e feedback tátil via API `Vibration`.
- **Fila dinâmica reordenável por gestos:** reorganização de faixas por arraste com `PanResponder`, além de ações rápidas de adição e limpeza da fila.
- **Extração local de metadados ID3v2 e capas:** importação múltipla de arquivos `.mp3` com leitura automática de título, artista, álbum, arte de capa (`APIC`/`PIC`) e duração em arquivos CBR e VBR.
- **Gestão completa de playlists:** criação, renomeação segura preservando faixas, capa personalizada (galeria ou presets), reprodução aleatória e detecção de arquivos locais ausentes.
- **Busca e catalogação inteligente:** pesquisa unificada por faixas, álbuns e artistas com telas dedicadas de agrupamento e seleção múltipla em lote.
- **Estatísticas de audição sincronizadas:** cálculo de tempo total reproduzido e rankings Top 5 de músicas, artistas e álbuns com fila offline de sincronização pendente.
- **Personalização visual:** alternância entre modo claro e escuro combinada a 6 paletas de destaque, animações suaves de foco (`Animated`) e identidade visual com o mascote *Nyx*.

---

## Arquitetura & Decisões Técnicas

- **Estratégia Híbrida Offline-First:** metadados leves da biblioteca, preferências visuais e estatísticas pendentes são persistidos em `@react-native-async-storage/async-storage` (filtrando payloads Base64 pesados para evitar estouro de quota), enquanto playlists e contadores consolidados sincronizam sob `users/{uid}/` no Firebase Realtime Database com operações incrementais (`ServerValue.increment`).
- **Parser Binário ID3v2 / MPEG em JS Puro (`components/ExtrairTags.js`):** decodificação direta sobre `Uint8Array` para interpretar cabeçalhos ID3v2, quadros `APIC`/`PIC` e cabeçalhos MPEG (`Xing`/`Info` ou estimativa de frames), eliminando dependências nativas externas incompatíveis com a Web.
- **Navegação Híbrida em 10 Telas (`App.js`):** `NativeStackNavigator` raiz para fluxo autenticado (`Login` e `Cadastro`) integrado a um `BottomTabNavigator` de 5 abas com pilhas aninhadas para detalhes de `Playlist`, `Álbum` e `Artista`.
- **Compatibilidade Android & Web (`config/config.js`):** camada utilitária que abstrai diálogos de confirmação (`Alert.alert` nativo vs. `window.confirm` no `react-native-web`), vibração e persistência de sessão do Firebase Auth (`getReactNativePersistence`).

---

## Stack Tecnológica

| Camada | Tecnologias / Pacotes |
| :--- | :--- |
| **Core & UI** | `react` (`^19.3.0`), `react-native` (`^0.88.1`), `react-native-web` (`^0.21.4`), `expo` (`~58.0.24`), `@expo/vector-icons` |
| **Navegação** | `@react-navigation/native`, `@react-navigation/bottom-tabs`, `@react-navigation/native-stack`, `react-native-screens`, `react-native-safe-area-context` |
| **Áudio & Mídia** | `expo-audio`, `@react-native-community/slider`, `expo-document-picker`, `expo-image-picker`, `expo-file-system` |
| **Persistência & Nuvem** | `firebase` (`^13.2.0` — Authentication & Realtime Database), `@react-native-async-storage/async-storage` |

---

## Estrutura do Projeto

```text
echo-music-player/
├── App.js                      # Estado global, áudio, rotas (Tabs + Stacks) e sincronização Firebase
├── index.js                    # Registro raiz do aplicativo no Expo
├── app.json                    # Configurações do Expo, permissões Android e plugin expo-audio
├── metro.config.js             # Configuração do bundler Metro
├── config/
│   └── config.js               # Inicialização Firebase via .env, temas, paletas e utilitários multiplataforma
├── components/
│   ├── ExtrairTags.js          # Parser binário ID3v2 e cálculo de duração MPEG em JS puro
│   ├── ReproduzirItens.js      # Player principal, controles, slider e fila com PanResponder
│   ├── ListarItens.js          # Biblioteca local, importação de MP3 e preferências de tema/paleta
│   ├── Playlists.js            # Listagem, criação e personalização de capas de playlists
│   ├── TelaPlaylist.js         # Visualização, ordenação e edição de faixas da playlist
│   ├── BuscarItens.js          # Busca unificada por faixas, álbuns e artistas
│   ├── TelaAlbum.js            # Agrupamento de músicas por álbum
│   ├── TelaArtista.js          # Agrupamento de músicas por artista
│   ├── Estatisticas.js         # Tempo de audição e rankings Top 5 sincronizados
│   ├── Login.js                # Autenticação com Firebase Auth
│   └── Cadastro.js             # Registro de novos usuários
├── assets/                     # Ícones, splash screen e ilustrações do mascote Nyx
├── docs/prints/                # Capturas de tela das principais interfaces
└── .env.example                # Modelo documentado das variáveis EXPO_PUBLIC_FIREBASE_*
```

---

## Como Executar Localmente

### Pré-requisitos
- **Node.js** 18+ e **npm**
- Aplicativo **Expo Go** no dispositivo móvel (ou emulador Android / navegador Web)
- Um projeto no [Firebase Console](https://console.firebase.google.com/) com **Authentication (E-mail/senha)** e **Realtime Database** habilitados

### Passo a passo

1. **Clone o repositório e instale as dependências:**
   ```bash
   git clone https://github.com/AlessandroMoreira19/echo-music-player.git
   cd echo-music-player
   npm install
   ```

2. **Configure as variáveis de ambiente do Firebase:**
   Copie o arquivo `.env.example` para `.env` na raiz do projeto e preencha as chaves do seu Web App do Firebase:
   ```bash
   cp .env.example .env
   ```
   Variáveis exigidas em `config/config.js`:
   - `EXPO_PUBLIC_FIREBASE_API_KEY`
   - `EXPO_PUBLIC_FIREBASE_AUTH_DOMAIN`
   - `EXPO_PUBLIC_FIREBASE_DATABASE_URL`
   - `EXPO_PUBLIC_FIREBASE_PROJECT_ID`
   - `EXPO_PUBLIC_FIREBASE_STORAGE_BUCKET`
   - `EXPO_PUBLIC_FIREBASE_MESSAGING_SENDER_ID`
   - `EXPO_PUBLIC_FIREBASE_APP_ID`

   No **Realtime Database → Regras**, configure o isolamento por usuário autenticado:
   ```json
   {
     "rules": {
       "users": {
         "$uid": {
           ".read": "auth != null && auth.uid === $uid",
           ".write": "auth != null && auth.uid === $uid"
         }
       }
     }
   }
   ```

3. **Inicie o servidor de desenvolvimento do Expo:**
   ```bash
   npm start
   ```
   Ou utilize os scripts específicos do `package.json`:
   - `npm run web` — executa diretamente no navegador (`expo start --web`)
   - `npm run android` — compila e abre no ambiente Android (`expo run:android`)
   - `npm run ios` — compila e abre no ambiente iOS (`expo run:ios`)

---

## Autor

Desenvolvido por **Alessandro Moreira**

- **Demo ao Vivo:** [echo-music-player-xi.vercel.app](https://echo-music-player-xi.vercel.app)
- **Portfólio:** [alessandromoreira19.vercel.app](https://alessandromoreira19.vercel.app)
- **Página do Projeto:** [alessandromoreira19.vercel.app/projetos/echo-music-player](https://alessandromoreira19.vercel.app/projetos/echo-music-player)
- **GitHub:** [@AlessandroMoreira19](https://github.com/AlessandroMoreira19)
