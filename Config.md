# Hyprland-Configuration
 This is just my saved Configuration file on Hyprland if my Arch linux ever gets corrupted and needs to reinstall it.


# This config is a STUB! This should never be generated.
# Use the default lua config from https://github.com/hyprwm/Hyprland/blob/main/example/hyprland.lua



$mainMod = SUPER
$terminal = kitty
$fileManager = dolphin
$menu = rofi -show run

# Switch workspaces
bind = $mainMod, 1, workspace, 1
bind = $mainMod, 2, workspace, 2
bind = $mainMod, 3, workspace, 3
bind = $mainMod, 4, workspace, 4
bind = $mainMod, 5, workspace, 5
bind = $mainMod, 6, workspace, 6
bind = $mainMod, 7, workspace, 7
bind = $mainMod, 8, workspace, 8
bind = $mainMod, 9, workspace, 9
bind = $mainMod, 0, workspace, 10

# Move focused window to workspace
bind = $mainMod SHIFT, 1, movetoworkspace, 1
bind = $mainMod SHIFT, 2, movetoworkspace, 2
bind = $mainMod SHIFT, 3, movetoworkspace, 3
bind = $mainMod SHIFT, 4, movetoworkspace, 4
bind = $mainMod SHIFT, 5, movetoworkspace, 5
bind = $mainMod SHIFT, 6, movetoworkspace, 6
bind = $mainMod SHIFT, 7, movetoworkspace, 7
bind = $mainMod SHIFT, 8, movetoworkspace, 8
bind = $mainMod SHIFT, 9, movetoworkspace, 9
bind = $mainMod SHIFT, 0, movetoworkspace, 10

bindm = SUPER, mouse:272, movewindow
bindm = SUPER, mouse:273, resizewindow

#Wallpaper_Switch
bind = $mainMod, O, exec, pkill swaybg && /home/jwo/themes/./switchwall.sh

#Commands_shortcut
bind = $mainMod, S, exec, poweroff
bind = $mainMod, Q, exec, $terminal
bind = $mainMod, C, killactive,
bind = $mainMod, M, exec, command -v hyprshutdown >/dev/null 2>&1 && hyprshutdown || hyprctl dispatch exit
bind = $mainMod, E, exec, $fileManager
bind = $mainMod, V, togglefloating,
bind = $mainMod, R, exec, $menu
bind = ALT, Tab, exec, rofi -show window
bind = $mainMod, P, exec, grim ~/screenshots/screenshot-$(date +%F_%H-%M-%S).png
bind = $mainMod, B, exec, ./livewall.sh
bind = $mainMod, O, exec, ./switchingwall.sh
bind = $mainMod, W, exec, .config/wofi/./wall-launcher.sh

decoration {
rounding = 12

blur {
enabled = true
size = 4
passes = 2
noise = 0.02
contrast = 1.0
brightness = 1.0
vibrancy = 0.15
}
}

exec-once = mpvpaper '*' /home/jwo/videos/toads.mp4 --mpv-options "loop panscan=1.0"
exec-once = sleep 1 & waybar
exec-once = nm-applet
exec-once = swaync
exec-once = brave

