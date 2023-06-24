### 🔖 Summary

Ketill is an API for dynamic device I/O. Derived from code for the [Ardenus Engine](https://github.com/whirvis/ardenus-engine), its original goal was to facilitate [game development](https://youtu.be/zCmMuOXr-Nk).
However, it has since evolved to support a wide range of applications. Ketill's primary objective is to provide a framework for defining I/O devices (e.g., keyboards, mice, gamepads, etc.) while keeping their implementation details separate.

### 📓 History

Development of Ketill began in the fall of 2021. While revising the Ardenus Engine, I decided to create a new input system from scratch, as the original was clunky.
At the time, Ketill was simply the engine's `input` package. As the package grew in size, I realized it could be its own library. This would allow seamless integration with other projects in the future.

After extensive refactoring, the `input` package was moved to a separate repository and reborn as a [Maven](https://maven.apache.org/) project, similar to its ancestor.
I also decided to split the library into modules to improve modularity and maintainability. Although Maven supports modules, they are sadly a nuisance to work with.
However, while tinkering with [FabricMC](https://fabricmc.net/) one night, I was introduced to [Gradle](https://gradle.org/). I was delighted by its succinct build scripts and module system.
As such, the decision was made to use it for future projects.

# 🚀 Getting Started
This section is a work in progress.