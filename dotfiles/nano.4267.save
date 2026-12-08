#!/usr/bin/env bash

set -e

echo "================================="
echo " Tommy's Hyprland Dotfiles Setup "
echo "================================="
echo

# --------------------------------------------------
# Paket
# --------------------------------------------------

PACKAGES=(
    hyprland
    kitty
    waybar
    thunar
    mako
    wlogout
    udiskie
    brightnessctl
    hyprpaper
    wireplumber
    stow
)

echo "Installerar paket..."
sudo pacman -S --needed "${PACKAGES[@]}"

# --------------------------------------------------
# Kataloger
# --------------------------------------------------

mkdir -p ~/.config
mkdir -p ~/.local/bin
mkdir -p ~/Pictures/Wallpapers

# --------------------------------------------------
# GNU STOW
# --------------------------------------------------

echo
echo "Skapar symlänkar..."

stow hypr
stow waybar
stow kitty
stow mako
stow wlogout
stow scripts

# --------------------------------------------------
# Skript
# --------------------------------------------------

echo
echo "Gör skript körbara..."

find "$HOME/.config/hypr/scripts" -type f -name "*.sh" -exec chmod +x {} \; 2>/dev/null || true

find "$HOME/.local/bin" -type f -exec chmod +x {} \; 2>/dev/null || true

# --------------------------------------------------
# Slut
# --------------------------------------------------

echo
echo "Klart!"
echo
echo "Starta om Hyprland eller logga ut/in."
