# Voyager_Elite_Force_Single-Player_Linux_Aos4
Voyager Elite Force: Single Player for Linux and AmigaOS4

A native Linux/AmigaOS4 port of Star Trek: Voyager — Elite Force — the single-player campaign (2000). It is the single-player companion to the Holomatch (multiplayer) port. The engine base is [lilium-voyager](https://github.com/clover-moe/lilium-voyager) with the GLES2.0 renderer; the single-player game logic (Raven's officially-released Elite Force SP source) runs as a native module. Full gamepad support and videos renders.

No game data is included. You need your own copy of the retail game (GOG release, original CD + patches, or an existing PC install).

Tested on Ubuntu 24.04.5 LST with AMD Ryzen 5 PRO 4650U with Radeon Graphic x12 and 16GO

Launch a game with this commandline:
./liliumvoyhm.x86_64 +set r_fullscreen 0 +set r_colorbits 0 +set r_depthbits 0 +set r_stencilbits 0 +set cl_renderer opengl2

If you have a old "hmconfig.cfg"

Please remove this: rm -f ~/.local/share/lilium-voyager/baseEF/hmconfig.cfg

HunoPPC
