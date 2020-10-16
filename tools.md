for a list of more standard game-making tools see the list of tools on The Way of Fighting Games [todo: link].

[awesome creative coding](https://github.com/terkelg/awesome-creative-coding#tools), an “awesome” list of creative coding tools, found on GitHub

for the old core creative frameworks from the late 2000s, i’d say:
- OpenFrameworks, C/C++, more friendly toward beginners
- Cinder, C/C++, less friendly experts

other things that might make interesting foundations:  
the choice is really up to the maker’s preference for language, and it’s libraries and community. Lua has the deepest history with game making. Haxe also has a long history with game making. C# is the standard modern general language, but now with MonoGame and Unity it caught up quickly. Java... uh... ... ??? What?

Most of these probably just rely on the SDL (C) library.

Speed would be hard to compare, but generally C > C++ > Lua > Haxe > CLI/JVM.
- Hashlink, Haxe, compiles to C, contains SDL as an optional library
- MonoGame, Mono, maybe uses CppSharp library to glue SDL (C/C++) code?
- LibGDX, Java with C/C++
- any simple Lua framework, since Lua embeds to C (C api) and is probably the fastest and most light-weight scripting language: Love2D, etc.

many creative libraries seem to be made to target the web (WebGL, html5’s canvas, javascript, etc.):  
- Processing / p5.js / etc.

i’m not sure of the capability of these libraries. Most just seem to be visual sketching tools. i’d personally stick to C/C++ stuff to ensure connecting to C/C++ libraries and for cross-platoform capability.

Otherwise... you know... you could just start at the core:
- SDL
- SFML
- etc.
- - -

https://eliasdaler.github.io/porting-to-sdl/, a writing about why he/she ported from SFML to SDL, after 8 years of using SFML, the library that made game programming click for him/her