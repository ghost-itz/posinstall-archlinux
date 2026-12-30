#!/bin/bash
set -u

# ==========================================================
# PARTE 1/3: APLICATIVOS E PACOTES NATIVOS (PACMAN)
# ==========================================================
GNOME_APPS=(
  gnome-calendar                   # Calendário
  showtime                         # Reprodutor de vídeo (GNOME)
  papers                           # Leitor de PDF/documentos
  loupe                            # Visualizador de imagens
  gnome-text-editor                # Editor de texto simples
  simple-scan                      # Digitalizador de documentos
  gnome-disk-utility               # Gerenciador de discos
  baobab                           # Analisador de uso de disco
  gnome-system-monitor             # Monitor de processos e recursos
  gnome-tweaks                     # Ajustes extras do GNOME
  gnome-browser-connector          # Integração com extensões GNOME
  gnome-shell-extension-appindicator # Bandeja do sistema (AppIndicator)
  alacarte                         # Editor de menus/atalhos .desktop
)

SISTEMA=(
  intel-ucode                      # Microcódigo Intel
  gparted                          # Editor gráfico de partições
  wget                             # Downloads via terminal
  flatpak                          # Suporte a Flatpak
  webapp-manager                   # Sites como apps (repositório extra)
  go                               # Linguagem/compilador Go
  nvtop                            # Monitor de GPU no terminal
)

MULTIMIDIA=(
  easytag                          # Editor de tags/metadados de áudio
  audacious                        # Reprodutor de música leve
  vlc                              # Reprodutor de vídeo
  vlc-plugins-all                  # Plugins/codecs extras do VLC
  ffmpegthumbnailer                # Miniaturas de vídeo no Nautilus
  gst-plugin-pipewire              # Integração GStreamer + PipeWire
  gst-libav                        # Codecs FFmpeg (GStreamer)
  gst-plugins-good                 # Plugins GStreamer estáveis
  gst-plugins-bad                  # Plugins GStreamer adicionais
  gst-plugins-ugly                 # Plugins GStreamer proprietários
)

DOWNLOADS=(
  qbittorrent                      # Cliente BitTorrent
)

JOGOS=(
  steam                            # Cliente Steam (repositório multilib)
  lutris                           # Gerenciador de jogos
  wine-staging                     # Wine (branch staging)
  wine-gecko                       # Motor HTML para Wine
  wine-mono                        # Runtime .NET para Wine
  gnutls                           # TLS/SSL (64 bits)
  lib32-gnutls                     # TLS/SSL (32 bits)
  vulkan-icd-loader                # Loader Vulkan (64 bits)
  lib32-vulkan-icd-loader          # Loader Vulkan (32 bits)
  gamemode                         # Otimizações para jogos (64 bits)
  lib32-gamemode                   # Otimizações para jogos (32 bits)
  lib32-libpulse                   # Áudio PulseAudio/PipeWire (32 bits)
)

PACOTES_PACMAN=(
  "${GNOME_APPS[@]}"
  "${SISTEMA[@]}"
  "${MULTIMIDIA[@]}"
  "${DOWNLOADS[@]}"
  "${JOGOS[@]}"
)

echo "=========================================="
echo "[1/3] Instalando ${#PACOTES_PACMAN[@]} pacotes nativos via pacman..."
echo "=========================================="
if ! sudo pacman -S --needed "${PACOTES_PACMAN[@]}"; then
  echo "Aviso: o pacman retornou erro em algum pacote. Revise a saída acima."
fi

# ==========================================================
# PARTE 2/3: YAY E PACOTES DO AUR
# ==========================================================
echo ""
echo "=========================================="
echo "[2/3] Configurando yay e pacotes do AUR..."
echo "=========================================="

if [ "$EUID" -eq 0 ]; then
  echo "Erro: a etapa do yay exige um usuário normal com sudo (makepkg bloqueia root)."
  exit 1
fi

sudo pacman -S --needed --noconfirm base-devel git

if ! command -v yay &>/dev/null; then
  TMP_DIR="$(mktemp -d)"
  trap 'rm -rf "$TMP_DIR"' EXIT

  echo "Clonando yay do AUR..."
  git clone https://aur.archlinux.org/yay.git "$TMP_DIR/yay"
  (
    cd "$TMP_DIR/yay"
    makepkg -si --noconfirm
  )
else
  echo "yay já está instalado."
fi

AUR_PACKAGES=(
  "heroic-games-launcher-bin"
  "microsoft-edge-stable-bin"
  "nvidia-580xx-dkms"
  "nvidia-580xx-utils"
  "lib32-nvidia-580xx-utils"
  "google-chrome"
)

AUR_INSTALLED=()
AUR_FAILED=()
AUR_TOTAL=${#AUR_PACKAGES[@]}
AUR_INDEX=0

for pkg in "${AUR_PACKAGES[@]}"; do
  AUR_INDEX=$((AUR_INDEX + 1))
  echo "[$AUR_INDEX/$AUR_TOTAL] Instalando $pkg..."
  if yay -S --needed --noconfirm "$pkg"; then
    AUR_INSTALLED+=("$pkg")
  else
    AUR_FAILED+=("$pkg")
  fi
  echo ""
done

# ==========================================================
# PARTE 3/3: FLATPAKS (POR CATEGORIA E DESCRIÇÃO)
# ==========================================================
echo ""
echo "=========================================="
echo "[3/3] Instalando aplicativos Flatpak..."
echo "=========================================="

# No Arch Linux, o pacote flatpak já configura o Flathub automaticamente.

FLATPAK_COMUNICACAO_IDS=(
  "org.telegram.desktop"
  "com.getmailspring.Mailspring"
)
FLATPAK_COMUNICACAO_DESC=(
  "Mensageiro"
  "Cliente de e-mail"
)

FLATPAK_DESENVOLVIMENTO_IDS=(
  "com.vscodium.codium"
)
FLATPAK_DESENVOLVIMENTO_DESC=(
  "Editor de código (fork open-source do VS Code)"
)

FLATPAK_PRODUTIVIDADE_IDS=(
  "org.onlyoffice.desktopeditors"
  "com.collaboraoffice.Office"
  "com.indomitusgroup.indipdf"
  "com.bitwarden.desktop"
  "com.todoist.Todoist"
)
FLATPAK_PRODUTIVIDADE_DESC=(
  "Suíte de escritório"
  "Suíte de escritório (Collabora Office)"
  "Visualizador/editor de PDF"
  "Gerenciador de senhas"
  "Gerenciador de tarefas e listas"
)

FLATPAK_EDUCACAO_IDS=(
  "dev.bragefuglseth.Fretboard"
  "com.felipekinoshita.Kana"
)
FLATPAK_EDUCACAO_DESC=(
  "Referência de acordes e escalas para violão/guitarra"
  "Prática de caracteres Kana (japonês)"
)

FLATPAK_NAVEGADORES_IDS=(
  "org.mozilla.firefox"
  "app.zen_browser.zen"
  "com.brave.Browser"
)
FLATPAK_NAVEGADORES_DESC=(
  "Navegador web"
  "Navegador web baseado em Firefox"
  "Navegador web focado em privacidade"
)

FLATPAK_MIDIA_IDS=(
  "com.spotify.Client"
  "io.github.mmarco94.tambourine"
  "io.github.aandrew_me.ytdn"
)
FLATPAK_MIDIA_DESC=(
  "Streaming de música"
  "Cliente/interface no Flathub (verifique o ID)"
  "Downloader de vídeos (interface para yt-dlp)"
)

FLATPAK_UTILITARIOS_IDS=(
  "org.jdownloader.JDownloader"
  "it.mijorus.gearlever"
  "io.github.prateekmedia.appimagepool"
  "net.filebot.FileBot"
)
FLATPAK_UTILITARIOS_DESC=(
  "Gerenciador de downloads"
  "Gerenciador de AppImages"
  "Gerenciador/catálogo de AppImages"
  "Organizador e renomeador de arquivos de mídia"
)

FLATPAK_IDS=(
  "${FLATPAK_COMUNICACAO_IDS[@]}"
  "${FLATPAK_DESENVOLVIMENTO_IDS[@]}"
  "${FLATPAK_PRODUTIVIDADE_IDS[@]}"
  "${FLATPAK_EDUCACAO_IDS[@]}"
  "${FLATPAK_NAVEGADORES_IDS[@]}"
  "${FLATPAK_MIDIA_IDS[@]}"
  "${FLATPAK_UTILITARIOS_IDS[@]}"
)

FLATPAK_DESCS=(
  "${FLATPAK_COMUNICACAO_DESC[@]}"
  "${FLATPAK_DESENVOLVIMENTO_DESC[@]}"
  "${FLATPAK_PRODUTIVIDADE_DESC[@]}"
  "${FLATPAK_EDUCACAO_DESC[@]}"
  "${FLATPAK_NAVEGADORES_DESC[@]}"
  "${FLATPAK_MIDIA_DESC[@]}"
  "${FLATPAK_UTILITARIOS_DESC[@]}"
)

FP_INSTALLED=()
FP_FAILED=()
FP_TOTAL=${#FLATPAK_IDS[@]}

for ((i = 0; i < FP_TOTAL; i++)); do
  app_id="${FLATPAK_IDS[$i]}"
  desc="${FLATPAK_DESCS[$i]}"
  num=$((i + 1))

  echo "[$num/$FP_TOTAL] Instalando $desc ($app_id)..."
  if flatpak install -y flathub "$app_id"; then
    FP_INSTALLED+=("$app_id — $desc")
  else
    FP_FAILED+=("$app_id — $desc")
  fi
  echo ""
done

# ==========================================================
# RESUMO FINAL
# ==========================================================
echo "=========================================="
echo "Resumo do AUR (yay)"
echo "=========================================="
echo "Sucesso (${#AUR_INSTALLED[@]}):"
if [ "${#AUR_INSTALLED[@]}" -eq 0 ]; then
  echo "  (nenhum)"
else
  for item in "${AUR_INSTALLED[@]}"; do
    echo "  - $item"
  done
fi

echo ""
echo "Falhas (${#AUR_FAILED[@]}):"
if [ "${#AUR_FAILED[@]}" -eq 0 ]; then
  echo "  (nenhuma)"
else
  for item in "${AUR_FAILED[@]}"; do
    echo "  - $item"
  done
fi

echo ""
echo "=========================================="
echo "Resumo dos Flatpaks"
echo "=========================================="
echo "Sucesso (${#FP_INSTALLED[@]}):"
if [ "${#FP_INSTALLED[@]}" -eq 0 ]; then
  echo "  (nenhum)"
else
  for item in "${FP_INSTALLED[@]}"; do
    echo "  - $item"
  done
fi

echo ""
echo "Falhas (${#FP_FAILED[@]}):"
if [ "${#FP_FAILED[@]}" -eq 0 ]; then
  echo "  (nenhuma)"
else
  for item in "${FP_FAILED[@]}"; do
    echo "  - $item"
  done
fi

[ "${#AUR_FAILED[@]}" -eq 0 ] && [ "${#FP_FAILED[@]}" -eq 0 ]
