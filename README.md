# Test Lib3D

A pure-PHP 3D rendering engine — no external dependency, just for fun.

Renders 3D objects (cubes, custom meshes) with lights, textures, and projection, entirely in PHP using GD.

![Example 1](/doc/example1.png "Example 1")

![Example 2](/doc/example2.png "Example 2")

## Requirements

- PHP >= 8.3 with GD extension
- A web server (Apache + PHP-FPM recommended)

## Getting started

### With Docker

```bash
cd architecture
./create-docker.sh
```

### With LXD

```bash
cd architecture
./create-lxd.sh
```

Once the environment is running, open `http://lib3d.lxd/` (LXD) or the Docker container IP in a browser.

## Playing with it

The `index.php` page lets you pick a scene and two rotation angles, then renders it in real time:

- **Cube** — a textured cube
- **Lumiere** — light sources demo
- **Objet** — complex meshes: helico, lotus, tank, tore, voiture

The page auto-increments the angle and reloads the image every 10 ms — it animates by itself.

You can also call the PHP scripts directly to generate a single PNG frame:

```
image_cube.php?va1=120&va2=30
image_light.php?va1=0&va2=45
image_objet.php?o=tank&va1=90&va2=15
```

## License

This program is distributed under the MIT License. For more information see the [./LICENSE.md](./LICENSE.md) file.
