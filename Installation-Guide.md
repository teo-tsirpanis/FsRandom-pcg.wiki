# Installation Guide

FsRandom.Pcg can be installed with two ways.

## Install with NuGet

FsRandom.Pcg can be [installed from NuGet](https://www.nuget.org/packages/FsRandom.Pcg/):

`PM> Install-Package FsRandom.Pcg`

## Install with Paket

FsRandom.Pcg is a single-file module. It's more lightweight to get it with [Paket GitHub dependencies](https://fsprojects.github.io/Paket/github-dependencies.html). To do so, just add the following line to your `paket.dependencies` file (depending on which RNG you will use):

`github teo-tsirpanis/FsRandom-pcg src/FsRandom.Pcg/Pcg64.fs`

and the following line to your paket.references file for the desired project:

`File:ErrorHandling.fs .`

Then, just type `paket install`.

## Some notes on FsRandom

FsRandom.Pcg is designed for use by [FsRandom](kos59125.github.io/FsRandom/) (the actual F# RNG library; this one is just the PCG algorithm). However, it's targeting the .NET Framework, not the .NET Standard like FsRandom.Pcg. Until .NET Standard 2.0 is released, FsRandom cannot be used on projects other than .NET Framework projects.I have submitted [an issue about FsRandom's portability](https://github.com/kos59125/FsRandom/issues/81), but [the project is not very active](https://github.com/kos59125/FsRandom/pulse).