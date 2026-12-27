# CachyOS Hyprland + Noctalia 설정 옮기기

이 Markdown 파일 하나에 설치·교체·복구 절차와 설정 데이터가 들어 있습니다. 파일 이름을 `cachyos-hypr-noctalia-migration.md`로 저장한 뒤 아래 순서대로 진행하세요. 대상 PC는 배포판을 재설치하지 않아도 됩니다.

이 설정은 `cachyos-hypr-noctalia 1.2.6-2`, Hyprland 0.57.2, Noctalia 5.8.0에서 가져왔습니다. Catppuccin 다크 테마, 상단 바의 배터리 위젯, 125% 화면 배율, 클릭 포커스, Vim 방향키, Kitty와 Swash 설정을 담고 있습니다. 프로그램 자체는 대상 PC에 설치합니다. 로그인 화면 설정과 개인 파일은 포함되어 있지 않습니다. [CachyOS 원본 설정](https://github.com/CachyOS/cachyos-hypr-noctalia)

## 1. 대상 PC에 프로그램 설치

**CachyOS**에서는 설정 패키지가 Hyprland, Noctalia, Kitty, Swash 등 관련 프로그램을 설치합니다.

```bash
sudo pacman -Syu --needed cachyos-hypr-noctalia upower firefox
```

대상 PC의 다른 CachyOS 데스크톱 설정 패키지와 충돌하면 그 패키지를 제거할 필요 없이 아래의 개별 설치 명령을 사용하세요. [CachyOS 패키지 정보](https://packages.cachyos.org/package/cachyos/any/cachyos-hypr-noctalia)

**Arch Linux**에서는 관련 프로그램을 개별 설치합니다.

```bash
sudo pacman -Syu --needed hyprland noctalia uwsm kitty dolphin firefox \
  upower xdg-desktop-portal-hyprland xorg-xhost hyprpicker gnome-text-editor \
  gnome-calculator btop grim slurp wl-clipboard qt6ct adw-gtk-theme
```

다른 배포판은 해당 배포판의 설치 방법을 따르세요. 현재 설정은 `hyprland.lua`와 Noctalia v5의 TOML을 사용합니다. 이전 버전이라면 교체 전 아래 설정 검사를 통과하는지 확인하세요. [Noctalia 설치 문서](https://docs.noctalia.dev/noctalia/v5.8.0/getting-started/installation/) · [Hyprland 설정 문서](https://wiki.hypr.land/0.57.0/configuring/core/)

## 2. 기존 설정을 백업하고 교체

대상 PC에서 ML4W 세션을 로그아웃한 뒤 `Ctrl+Alt+F3` 등으로 TTY에 로그인하세요. 아래 명령은 Bash 및 기본 경로인 `~/.config`, `~/.local/state`를 기준으로 합니다. 문서를 내려받은 폴더에서 실행하세요. 다른 셸을 쓰고 있다면 먼저 `bash`를 실행하세요.

이 블록은 **이 Markdown 파일**에서 설정을 추출하고, 두 프로그램에서 설정을 검증한 후에만 기존 파일을 옮깁니다. 출력되는 `Backup:` 경로를 기록해 두세요. ML4W가 설정 폴더를 심볼릭 링크로 관리한다면 링크 자체를 백업합니다. Noctalia의 기존 GUI 설정도 함께 백업해 새 설정이 우선 적용되도록 합니다. [Noctalia 설정 우선순위](https://docs.noctalia.dev/noctalia/v5.8.0/configuration/#which-value-wins)

```bash
(
  set -euo pipefail
  guide="$PWD/cachyos-hypr-noctalia-migration.md"
  test -r "$guide" || { printf '문서 파일이 있는 폴더에서 실행하세요.\n' >&2; exit 1; }

  workdir=$(mktemp -d "$HOME/cachyos-dotfiles.XXXXXX")
  awk '
    { sub(/\r$/, "") }
    $0 == "<!-- DOTFILES_PAYLOAD_BEGIN -->" { reading = 1; next }
    $0 == "<!-- DOTFILES_PAYLOAD_END -->" { exit }
    reading && $0 !~ /^```/ { print }
  ' "$guide" | base64 --decode > "$workdir/dotfiles.tar.gz"

  cd "$workdir"
  printf '%s  %s\n' 'd150f24411d20b9892413a48b42f7f37e1b20cad99634663eab93acd2a1d734c' dotfiles.tar.gz | sha256sum -c -
  tar -xzf dotfiles.tar.gz
  cd cachyos-hypr-noctalia-dotfiles
  bundle="$PWD/config"

  Hyprland --verify-config -c "$bundle/hypr/hyprland.lua"
  noctalia config validate "$bundle/noctalia/config.toml"

  backup=$(mktemp -d "$HOME/ml4w-backup.XXXXXX")
  printf 'Backup: %s\n' "$backup"
  mkdir -p "$HOME/.config"
  for name in hypr noctalia kitty swash; do
    old="$HOME/.config/$name"
    if [ -e "$old" ] || [ -L "$old" ]; then
      mv -- "$old" "$backup/$name"
    fi
    cp -a -- "$bundle/$name" "$HOME/.config/"
  done

  old_state="$HOME/.local/state/noctalia/settings.toml"
  if [ -e "$old_state" ] || [ -L "$old_state" ]; then
    mv -- "$old_state" "$backup/noctalia-settings.toml"
  fi
  printf 'Extracted settings: %s\n' "$bundle"
)
```

## 3. 새 세션에서 확인

로그인 화면에서 **Hyprland (uwsm-managed)**를 선택하세요. 로그인 화면 없이 TTY에서 시작한다면 `uwsm start -e -D Hyprland hyprland.desktop`을 실행하세요. Noctalia는 세션에서 자동으로 시작됩니다. [CachyOS 세션 시작 가이드](https://wiki.cachyos.org/configuration/desktop_environments/hyprland/#migrating-from-another-dewm)

| 동작 | 단축키 |
| --- | --- |
| 현재 모니터의 워크스페이스 전환 | `Super+1~3` |
| 지정한 모니터로 전환 | `Super+Ctrl+1~3` |
| 왼쪽·아래·위·오른쪽 창으로 포커스 이동 | `Super+H/J/K/L` |
| 선택한 창을 왼쪽·아래·위·오른쪽으로 이동 | `Super+Shift+H/J/K/L` |
| Noctalia 설정 열기 | `Super+Z` |

- 화면 크기는 `~/.config/hypr/config/monitors.lua`에서 조절합니다. 현재 스냅샷에는 `scale = "1.25"`가 들어 있습니다. 여러 모니터의 전환 단축키를 쓰려면 `hyprctl monitors`로 연결 이름을 확인하고 `~/.config/hypr/config/variables.lua`의 `MONITOR1`~`MONITOR3`에 넣으세요. [Hyprland 모니터 문서](https://wiki.hypr.land/0.57.0/configuring/core/monitors/)
- 내장 배터리가 있는 PC에서는 상단 바의 볼륨 오른쪽에 배터리 위젯이 표시됩니다. [Noctalia 배터리 문서](https://docs.noctalia.dev/noctalia/v5.8.0/bar/widgets/battery/)
- Qt 테마와 커서 환경 변수도 맞추려면 `Extracted settings:` 경로의 `uwsm/env`를 기존 `~/.config/uwsm/env`에 반영하세요. 기존 파일이 없다면 복사하면 됩니다. `Bibata-Modern-Ice` 커서는 대상 PC에도 설치되어 있어야 합니다. [CachyOS UWSM 설정 가이드](https://wiki.cachyos.org/configuration/desktop_environments/hyprland/#location-config-uwsm)
- `Print`는 기본적으로 Swash로 캡처를 보냅니다. Swash가 없는 PC에서는 Noctalia 설정의 **Shell → Screenshot**에서 외부 명령으로 보내는 옵션을 끄고 파일 저장이나 클립보드를 선택할 수 있습니다. [CachyOS 스크린샷 가이드](https://wiki.cachyos.org/configuration/desktop_environments/hyprland/#faq)

## ML4W 설정으로 복구

Hyprland에서 로그아웃하고 TTY로 돌아오세요. 아래 첫 줄의 `ml4w-backup.XXXXXX`를 설치할 때 출력된 실제 백업 폴더 이름으로 바꿔 실행하세요. 지금 설정은 필요할 때 다시 꺼낼 수 있도록 `~/noctalia-replaced.*`으로 옮깁니다.

```bash
(
  set -eu
  backup="$HOME/ml4w-backup.XXXXXX"
  test -d "$backup" || { printf '실제 백업 경로를 지정하세요.\n' >&2; exit 1; }
  replaced=$(mktemp -d "$HOME/noctalia-replaced.XXXXXX")
  for name in hypr noctalia kitty swash; do
    current="$HOME/.config/$name"
    if [ -e "$current" ] || [ -L "$current" ]; then
      mv -- "$current" "$replaced/$name"
    fi
    if [ -e "$backup/$name" ] || [ -L "$backup/$name" ]; then
      cp -a -- "$backup/$name" "$current"
    fi
  done

  current_state="$HOME/.local/state/noctalia/settings.toml"
  if [ -e "$current_state" ] || [ -L "$current_state" ]; then
    mv -- "$current_state" "$replaced/noctalia-settings.toml"
  fi
  if [ -e "$backup/noctalia-settings.toml" ] || [ -L "$backup/noctalia-settings.toml" ]; then
    mkdir -p "$HOME/.local/state/noctalia"
    cp -a -- "$backup/noctalia-settings.toml" "$current_state"
  fi
  printf 'Replaced settings: %s\n' "$replaced"
)
```

복구 후 사용하던 ML4W 세션으로 로그인하세요. 3단계의 UWSM 환경 변수를 따로 반영했다면 해당 변경도 원래대로 되돌리면 됩니다.

## 내장 설정 데이터

<details>
<summary>설정 압축 데이터</summary>

<!-- DOTFILES_PAYLOAD_BEGIN -->
```text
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
```
<!-- DOTFILES_PAYLOAD_END -->

</details>
