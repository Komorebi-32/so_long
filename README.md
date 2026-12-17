*This project has been created as part of the 42 curriculum by bkaras-g.*

# so_long

## Description

`so_long` is a small 2D game written in C with the MiniLibX, the graphics library of 42. The player collects every object on the map, then reaches the exit. The terminal shows the number of moves.

Before it starts, the game checks that the map is valid:

- the map is a rectangle, closed by walls
- it has one player, one exit and at least one object to collect
- the player can reach every object and the exit
- it fits on the screen

## Instructions

You need Linux, a C compiler, `make`, and the X11 libraries (`libx11-dev` and `libxext-dev` on Debian and Ubuntu).

```bash
git clone --recursive https://github.com/Komorebi-32/so_long.git
cd so_long
make -C minilibx-linux
make
./so_long 'valid_map_10*10.ber'
```

`--recursive` also downloads the MiniLibX, in the version used for the project.

| Key | Action |
|---|---|
| `W` `A` `S` `D` or the arrows | Move |
| `Escape` | Quit |

### Maps

A map is a text file with the extension `.ber`:

| Character | Meaning |
|---|---|
| `1` | Wall |
| `0` | Empty space |
| `P` | Player |
| `C` | Object to collect |
| `E` | Exit |

```
1111111
1P0C0E1
1111111
```

The folder `test_maps` contains valid and invalid maps.

## Resources

- [MiniLibX documentation](https://harm-smits.github.io/42docs/libs/minilibx)
- [Flood fill algorithm](https://en.wikipedia.org/wiki/Flood_fill)
- [Subject](fr.subject.so_long.pdf) (PDF, in French)

### How AI was used

- AI was used as a teaching assistant. Apart from some rare boilerplate, the code was not generated with AI.
- This README was drafted with Claude (Anthropic) from the source code and the subject.

## License

My code is under the [GPL-3.0](LICENSE) license. Some images in `Sprites` come from a Harry Potter game for the Game Boy Color. They belong to their owners and are not covered by this license.
