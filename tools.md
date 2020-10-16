for a list of more standard game-making tools see the list of tools on The Way of Fighting Games [todo: link].

[awesome creative coding](https://github.com/terkelg/awesome-creative-coding#tools), an “awesome” list of creative coding tools, found on GitHub  
creative applications site?

# core frameworks
## old but gold
as any indian will tell you  
old core creative frameworks from the late 2000s, i’d say:
- OpenFrameworks, C/C++, more friendly toward beginners
- Cinder, C/C++, less friendly experts

## high-level, high-power
the choice is really up to the maker’s preference for language, and it’s libraries and community. Lua has the deepest history with game making. Haxe also has a long history with game making. C# is the standard modern general language, but now with MonoGame and Unity it caught up quickly. Java... uh... ... ??? What?

Most of these probably just rely on the SDL (C) library.

Speed is too difficult to compare. I generally think: C > C++ > Lua > Haxe/HashLink > CLI/JVM. But with compiler optimizations, those VMs have been getting closer and closer to Lua.
- (some minimal framework?), Lua, probably still the lightest and fastest scripting language
- MonoGame, Mono, maybe uses CppSharp library to glue SDL (C/C++) code?
- Hashlink, Haxe, compiles to C, contains SDL as an optional library
- LibGDX, Java with C/C++, for the Java/JVM world, maybe nicer with Kotlin now?, provides a 2D scene graph for 2D game-making, but that’s really it for game specific features
- Kha, Haxe, this one never seemed to catch on...

## high and higher!
- Unity, the swiss army knife of game-making can be used for anything, right?
- OpenFL, Haxe, Flash api with Haxe power, maybe crippled by it’s desire to support every platform... i mean every platform!: web, flash, strange old phones?

## get low, low, low ,loooooww
Otherwise... you know... you could just start with the core.. i mean... they used to be considered high-level! If you do get down to this level, you have the power to choose whatever language you want!, including one that you’ve made!
- SDL
- SFML
- ...?

# additional creative tools
see that awesome list for extra stuff. i’m just afraid that many creative libraries seem to be made to target the web (WebGL, html5’s canvas, javascript, etc.)  
- Processing / p5.js / etc.
- [todo: go through list]

that sorta sucks...

i’m not sure of the capability of these libraries. Is p5 supposed to be a mere visual tool or a full framework? Most of the “creative” tools just seem to be visual sketching tools. i’d personally stick to C/C++ based stuff to ensure connecting to C/C++ libraries and for cross-platoform capability.

- - -

games from scratch discord

https://eliasdaler.github.io/porting-to-sdl/, a writing about why a game maker ported from SFML to SDL, after 8 years of using SFML, the library that made game programming click for him/her
  - also note how long he effing took to make anything working at such a low level! Yikes!!

didn’t make the cut:
- Kha, Haxe, this just never caught on... no clue why though