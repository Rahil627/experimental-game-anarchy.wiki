for a list of more standard game-making tools see the list of tools on The Way of Fighting Games [todo: link].

[awesome creative coding](https://github.com/terkelg/awesome-creative-coding#tools), an “awesome” list of creative coding tools, found on GitHub  
creative applications site?

### old but gold
as any indian will tell you  
old core creative frameworks from the late 2000s, i’d say:
- OpenFrameworks, C/C++, more friendly toward beginners
- Cinder, C/C++, less friendly experts
- LibGDX, Java with C/C++, for the Java/JVM world, maybe nicer with Kotlin now?, provides a 2D scene graph for 2D game-making, but that’s really it for game specific features

### high-level
the choice is really up to the maker’s preference for language, and it’s libraries and community. Lua has the deepest history with game making. Haxe also has a long history with game making. C# is the standard modern general language, but now with MonoGame and Unity it caught up quickly. Java... uh... ... ??? What?

Most of these probably just rely on the SDL (C) library.

Speed is too difficult to compare. I generally think: C > C++ > Lua > Haxe/HashLink > CLI/JVM. But with compiler optimizations, those VMs have been getting closer and closer to Lua.
- (no framework?), Lua, probably still the lightest and fastest scripting language, fetch some SDL bindings ‘n go?
- MonoGame, Mono, maybe uses CppSharp library to glue SDL (C/C++) code?
- Hashlink, Haxe, compiles to C, contains SDL as an optional library
- Kha, Haxe, this one never seemed to catch on...

### a little higher, please?
- OpenFL, Haxe, Flash api with Haxe power, but maybe crippled by it’s desire to be compatible with Flash and Web and ... everything really

many creative libraries seem to be made to target the web (WebGL, html5’s canvas, javascript, etc.):  
- Processing / p5.js / etc.

i’m not sure of the capability of these libraries. Most just seem to be visual sketching tools. i’d personally stick to C/C++ stuff to ensure connecting to C/C++ libraries and for cross-platoform capability.

### low-level
Otherwise... you know... you could just start with the core.. i mean... they used to be considered high-level!
- SDL
- SFML
- ...?
- - -

https://eliasdaler.github.io/porting-to-sdl/, a writing about why a game maker ported from SFML to SDL, after 8 years of using SFML, the library that made game programming click for him/her
  - also note how long he effing takes to make anything working at such a low level! Yikes!!

didn’t make the cut:
- Kha, Haxe, this just never caught on... no clue why though