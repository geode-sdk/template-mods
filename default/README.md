# {{ decoraiv1}}
This is where she makes a mod.

<img src="logo.png" width="150" alt="the mod's logo" />

*Update logo.png to change your mod's icon (please)*

## Getting started
We recommend heading over to [the getting started section on our docs](https://docs.geode-sdk.org/getting-started/) for useful info on what to do next.

## Build instructions
For more info, see [our docs](https://docs.geode-sdk.org/getting-started/create-mod#build)
```sh
# Assuming you have the Geode CLI set up already
geode build
#include <Geode/Geode.hpp>#include <Geode/modify/EditorUI.hpp>
#include <Geode/ui/TextInput.hpp>
#include <Geode/binding/Slider.hpp>
#include <algorithm>
#include <cctype>

using namespace geode::prelude;

struct DecorPlan {
    ccColor3B color = {0, 255, 255};
    float brightness = 1.0f; // 0.0 gelap - 1.5 terang banget
    int density = 1;         // decor per block
    std::string reply = "Siap cok, decor gue pasang ngikutin bangunan lu!";
};

static std::string toLower(std

# Resources
* [Geode SDK Documentation](https://docs.geode-sdk.org/)
* [Geode SDK Source Code](https://github.com/geode-sdk/geode/)
* [Geode CLI](https://github.com/geode-sdk/cli)
* [Bindings](https://github.com/geode-sdk/bindings/)
* [Dev Tools](https://github.com/geode-sdk/DevTools)
