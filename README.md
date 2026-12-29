<div align="center">

# ✦ dots

**A cozy Wayland desktop built on Niri, Noctalia and Catppuccin Mocha**

![Linux](https://img.shields.io/badge/Linux-1e1e2e?style=for-the-badge&logo=linux&logoColor=cdd6f4)
![Niri](https://img.shields.io/badge/WM-Niri-89b4fa?style=for-the-badge&labelColor=1e1e2e)
![Noctalia](https://img.shields.io/badge/Shell-Noctalia-cba6f7?style=for-the-badge&labelColor=1e1e2e)
![Theme](https://img.shields.io/badge/Theme-Catppuccin_Mocha-f5c2e7?style=for-the-badge&labelColor=1e1e2e)

<img src="screenshot.png" alt="Desktop preview" width="900">

[Setup](#-setup) · [Install](#-install) · [Keybinds](#%EF%B8%8F-keybinds) · [Structure](#-structure)

</div>

---

## 🧩 Setup

| Role | Tool |
| :--- | :--- |
| Compositor | [Niri](https://github.com/YaLTeR/niri) |
| Desktop shell | [Noctalia](https://github.com/noctalia-dev) |
| Terminal | [Kitty](https://sw.kovidgoyal.net/kitty/) |
| Shell | Zsh · Oh My Zsh · Powerlevel10k |
| Launcher | [Fuzzel](https://codeberg.org/dnkl/fuzzel) |
| Files | [Yazi](https://yazi-rs.github.io/) |
| Visualizer | [Cava](https://github.com/karlstav/cava) |
| Fetch | [Fastfetch](https://github.com/fastfetch-cli/fastfetch) |
| Font | JetBrainsMono Nerd Font |

## 🚀 Install

```bash
git clone https://github.com/ohhraiyan/dots.git
cd dots
chmod +x install.sh
./install.sh
```

> [!NOTE]
> Existing configs are moved to `~/.config-backup-<timestamp>` first. The script copies files only; install the tools above yourself.

> [!IMPORTANT]
> Some files contain `/home/raiyan` paths. Replace them with yours:
> ```bash
> sed -i "s|/home/raiyan|$HOME|g" ~/.config/fuzzel/fuzzel.ini ~/.config/noctalia/noctalia.toml
> ```

<details>
<summary><b>Zsh (manual)</b></summary>

<br>

The installer skips Zsh. You need [Oh My Zsh](https://ohmyz.sh/), [Powerlevel10k](https://github.com/romkatv/powerlevel10k), `zsh-autosuggestions` and `zsh-syntax-highlighting`. From the repo folder:

```bash
cp -i .config/zsh/.zshrc .config/zsh/.p10k.zsh ~/
```

</details>

## ⌨️ Keybinds

`Mod` is the Super key in a normal session. Press `Mod` + `Shift` + `/` for the on-screen list.

| Keys | Action |
| :--- | :--- |
| `Mod` `T` | Terminal |
| `Mod` `A` | Launcher |
| `Mod` `E` / `Y` | Nautilus / Yazi |
| `Mod` `B` / `Z` | Brave / Zen |
| `Mod` `Q` | Close window |
| `Mod` `Tab` | Overview |

<details>
<summary><b>More keybinds</b></summary>

<br>

| Keys | Action |
| :--- | :--- |
| `Mod` `H` `J` `K` `L` | Move focus |
| `Mod` `Ctrl` `H` `J` `K` `L` | Move window / column |
| `Mod` `1`–`9` | Switch workspace |
| `Mod` `Shift` `1`–`9` | Send column to workspace |
| `Mod` `R` | Cycle column width |
| `Mod` `F` | Maximize column |
| `Mod` `Shift` `F` | Fullscreen |
| `Mod` `W` | Toggle floating |
| `Mod` `V` | Tabbed column |
| `Mod` `Shift` `C` | Floating Cava |
| `Ctrl` `Shift` `Esc` | btop |
| `Mod` `Shift` `E` | Quit Niri |

</details>

## 📁 Structure

```text
dots/
├── .config/
│   ├── cava/
│   ├── fastfetch/
│   ├── fuzzel/
│   ├── kitty/
│   ├── niri/
│   ├── noctalia/
│   ├── yazi/
│   └── zsh/
├── install.sh
├── screenshot.png
└── README.md
```

<div align="center">

**Simple · Minimal · Cozy**

</div>
