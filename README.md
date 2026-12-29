# nix-vite-plus

i'm too lazy to manage all dependencies. just download binary and execute it.

# How to use

## Run directly

```sh
nix run github:x-ryoppippi/nix-vite-plus -- --help
```

## Use as a package

```nix
{
  inputs = {
    nixpkgs.url = "github:NixOS/nixpkgs/nixos-unstable";
    nix-vite-plus.url = "github:x-ryoppippi/nix-vite-plus";
  };

  outputs = { nixpkgs, nix-vite-plus, ... }:
    let
      system = "aarch64-darwin"; # change to your system
      pkgs = import nixpkgs { inherit system; };
    in
    {
      devShells.${system}.default = pkgs.mkShell {
        packages = [ nix-vite-plus.packages.${system}.vp ];
      };
    };
}
```

## Use as an overlay

```nix
{
  inputs = {
    nixpkgs.url = "github:NixOS/nixpkgs/nixos-unstable";
    nix-vite-plus.url = "github:x-ryoppippi/nix-vite-plus";
  };

  outputs = { nixpkgs, nix-vite-plus, ... }:
    let
      pkgs = import nixpkgs {
        system = "aarch64-darwin"; # change to your system
        overlays = [ nix-vite-plus.overlays.default ];
      };
    in
    {
      # `vite-plus` is now available in pkgs
      devShells.default = pkgs.mkShell {
        packages = [ pkgs.vite-plus ];
      };
    };
}
```

## Sponsors

<p align="center">
    <a href="https://github.com/sponsors/ryoppippi">
        <picture>
            <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/x-ryoppippi/.github/main/sponsors/sponsors.dark.svg">
            <img src="https://raw.githubusercontent.com/x-ryoppippi/.github/main/sponsors/sponsors.svg" alt="Sponsors">
        </picture>
    </a>
</p>

<p align="center">
    <a href="https://coderabbit.link/ryoppippi">CodeRabbit</a> ·
    <a href="https://blacksmith.sh">Blacksmith</a> ·
    <a href="https://github.com/sponsors/ryoppippi">Sponsor ryoppippi</a>
</p>
