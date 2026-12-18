# TradingPlatform (0.6.5 Beta)

## Minecraft Plugin Bukkit/Spigot (1.12)

[JavaDoc](https://zendalminecraft.github.io/TradingPlatform/)


## Paper 1.21.1 port (Lakuna-2901 fork, 1.0-lakuna.1)

Ported to Paper 1.21.1 / Java 21 (api-version '1.21'), Maven build with
shaded dependencies (Nitrite, MongoDB driver, scalecube socketio, Guice).
Default storage changed from MongoDB to Local (Nitrite file) so the plugin
enables without a Mongo server; set storage.type back to MongoDB in
config.yml to use Mongo. Socket server remains disabled by default.
Colored wool/glass materials updated. License (MIT) unchanged, in the jar.
